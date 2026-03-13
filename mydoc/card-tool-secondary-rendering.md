# 卡片 Tool 流式二次渲染方案

## 问题描述

在基于 Spring AI 的 Agent 中，存在一类"卡片 Tool"：其执行结果不回传给 LLM 继续推理，而是配置了 `returnDirect=true`，**直接返回给前端渲染 UI 卡片**。整个链路使用流式协议（`Flux`/SSE）。

**需求**：在卡片数据到达前端之前，需要对 Tool 返回的内容进行**二次渲染/转换**（如补充数据、格式转换、权限过滤等），但不想侵入 Tool 本身的实现。

---

## Spring AI 相关机制回顾

### returnDirect 的流式流转路径

```
ToolCallback.call()
  ↓ 返回 String (卡片数据 JSON)
DefaultToolCallingManager.executeToolCalls()
  ↓ 封装为 ToolResponseMessage.ToolResponse
ToolExecutionResult (returnDirect=true)
  ↓
ToolCallAdvisor.handleToolCallRecursion()  [流式分支]
  ↓ 检测到 returnDirect=true
ToolExecutionResult.buildGenerations()
  ↓ ToolResponseMessage → Generation (AssistantMessage)
Flux<ChatClientResponse>  ← 此处卡片数据已在流中
  ↓
前端
```

**关键**：当 `returnDirect=true` 时，`ToolCallAdvisor` 将工具结果转换为 `Generation`，直接注入到 `Flux<ChatClientResponse>` 流中，不再走 LLM 轮询。**拦截窗口在 `ToolCallAdvisor` 之外（上游）**。

---

## 可用方案

### 方案一：自定义 StreamAdvisor（推荐）

在 Advisor 链中插入一个自定义 `StreamAdvisor`，包裹 `nextStream()` 的 `Flux`，对流中的 `ChatClientResponse` 进行判断和转换。

**优点**：无侵入、符合 Spring AI 设计模式、可复用
**关键**：需要能识别哪些 chunk 来自 `returnDirect` 卡片 Tool（可通过约定 metadata key 或 Generation 的 finishReason 识别）

```java
@Component
public class CardRenderingAdvisor implements StreamAdvisor {

    @Override
    public String getName() {
        return "CardRenderingAdvisor";
    }

    @Override
    public int getOrder() {
        // ToolCallAdvisor 的 order = Ordered.HIGHEST_PRECEDENCE + 300
        // 设置比 ToolCallAdvisor 更大的值，确保在其外层执行（后处理）
        return Ordered.HIGHEST_PRECEDENCE + 400;
    }

    @Override
    public Flux<ChatClientResponse> adviseStream(
            ChatClientRequest chatClientRequest,
            StreamAdvisorChain streamAdvisorChain) {

        return streamAdvisorChain.nextStream(chatClientRequest)
                .map(response -> {
                    if (isCardToolResponse(response)) {
                        return applySecondaryRendering(response);
                    }
                    return response;
                });
    }

    private boolean isCardToolResponse(ChatClientResponse response) {
        if (response.chatResponse() == null) return false;
        return response.chatResponse().getResults().stream()
                .anyMatch(g -> g.getOutput() instanceof AssistantMessage msg
                        // 约定：卡片 Tool 在 metadata 中标记 "card" = true
                        && Boolean.TRUE.equals(g.getMetadata().get("card")));
    }

    private ChatClientResponse applySecondaryRendering(ChatClientResponse response) {
        // 在这里做二次渲染：补充数据、格式转换、权限过滤等
        ChatResponse original = response.chatResponse();
        List<Generation> transformed = original.getResults().stream()
                .map(g -> {
                    String rawCard = g.getOutput().getText();
                    String renderedCard = renderCard(rawCard);  // 你的渲染逻辑
                    return new Generation(
                            new AssistantMessage(renderedCard, g.getOutput().getMetadata()),
                            g.getMetadata()
                    );
                })
                .toList();

        ChatResponse newResponse = new ChatResponse(transformed, original.getMetadata());
        return ChatClientResponse.builder()
                .chatResponse(newResponse)
                .context(response.context())
                .build();
    }

    private String renderCard(String rawCard) {
        // 二次渲染逻辑
        return rawCard;
    }
}
```

**注册到 ChatClient：**

```java
ChatClient.builder(chatModel)
    .defaultAdvisors(new CardRenderingAdvisor())
    .build();
```

---

### 方案二：继承 ToolCallAdvisor，覆写 Hook 方法

`ToolCallAdvisor` 预留了多个 Hook，其中 `doAfterStream()` 在**每次工具执行完成后**触发。

**适用场景**：需要在工具调用循环内部做拦截（含非 returnDirect 的工具）
**注意**：此方法在 returnDirect 分支中也会被调用，但时机稍早，拿到的是 `ChatClientResponse` 整体，需自行判断

```java
public class CardAwareToolCallAdvisor extends ToolCallAdvisor {

    public CardAwareToolCallAdvisor(ToolCallingManager toolCallingManager) {
        super(toolCallingManager);
    }

    @Override
    protected ChatClientResponse doAfterStream(
            ChatClientRequest request,
            ChatClientResponse response) {
        // 可在此处对 returnDirect 结果做二次处理
        return applyCardRendering(response);
    }

    private ChatClientResponse applyCardRendering(ChatClientResponse response) {
        // 判断并转换卡片数据
        return response;
    }
}
```

**限制**：Hook 方法在所有工具执行后都触发，需要额外逻辑区分卡片 Tool。

---

### 方案三：在 ToolCallback 中做渲染（最简单但有侵入）

直接在卡片 Tool 的 `call()` 实现中完成二次渲染，返回已经渲染好的数据。

```java
public class CardToolCallback implements ToolCallback {

    @Override
    public String call(String toolInput, ToolContext toolContext) {
        String rawData = fetchCardData(toolInput);
        // 渲染逻辑耦合在此
        return renderCard(rawData, toolContext);
    }
}
```

**优点**：简单直接
**缺点**：渲染逻辑与工具逻辑耦合，多个卡片 Tool 需要重复，不符合单一职责

---

### 方案四：自定义 ToolCallingManager

替换默认的 `DefaultToolCallingManager`，在 `executeToolCalls()` 返回的 `ToolExecutionResult` 中对 `conversationHistory` 里的 `ToolResponseMessage` 进行二次处理。

```java
public class CardRenderingToolCallingManager implements ToolCallingManager {

    private final DefaultToolCallingManager delegate;

    @Override
    public ToolExecutionResult executeToolCalls(Prompt prompt, ChatResponse chatResponse) {
        ToolExecutionResult result = delegate.executeToolCalls(prompt, chatResponse);

        // 对 conversationHistory 中的 ToolResponseMessage 做二次渲染
        List<Message> transformed = result.conversationHistory().stream()
                .map(msg -> {
                    if (msg instanceof ToolResponseMessage trm) {
                        return renderToolResponseMessage(trm);
                    }
                    return msg;
                })
                .toList();

        return new DefaultToolExecutionResult(transformed, result.returnDirect());
    }

    private ToolResponseMessage renderToolResponseMessage(ToolResponseMessage original) {
        List<ToolResponseMessage.ToolResponse> rendered = original.getResponses().stream()
                .map(r -> new ToolResponseMessage.ToolResponse(
                        r.id(), r.name(), renderCard(r.responseData())))
                .toList();
        return new ToolResponseMessage(rendered, original.getMetadata());
    }
}
```

**优点**：拦截点最早，returnDirect 和非 returnDirect 均可处理
**注意**：需要通过 `ToolCallAdvisor.Builder` 注入自定义 Manager

---

## 方案对比

| 方案 | 侵入性 | 精确性 | 流式支持 | 推荐度 |
|------|--------|--------|----------|--------|
| 自定义 StreamAdvisor | 无侵入 | 高（可精细过滤） | 原生支持 | ★★★★★ |
| 继承 ToolCallAdvisor | 低侵入 | 中（每次循环触发） | 支持 | ★★★☆☆ |
| ToolCallback 内渲染 | 高侵入 | 高 | 支持 | ★★☆☆☆ |
| 自定义 ToolCallingManager | 低侵入 | 最早拦截 | 支持 | ★★★★☆ |

---

## 推荐方案与约定

**推荐方案一（自定义 StreamAdvisor）+ 方案四（自定义 ToolCallingManager）组合**：

1. **卡片 Tool 约定**：在 `ToolMetadata` 或返回的 JSON 中加入标识字段，让 Advisor 能识别
2. **自定义 StreamAdvisor** 负责流中的 chunk 转换，保持对 Flux 的完整控制
3. 若需要最早拦截（渲染依赖完整的 Tool 结果），用自定义 `ToolCallingManager`

```
[Card Tool]
    ↓ returnDirect=true + metadata标记
[ToolCallingManager] ← 可选：最早拦截点
    ↓
[ToolCallAdvisor] 内部处理
    ↓
Flux<ChatClientResponse>
    ↓
[CardRenderingAdvisor] ← 推荐主拦截点
    ↓
前端（已渲染的卡片数据）
```

---

## 相关源码位置

| 组件 | 文件路径 |
|------|--------|
| `StreamAdvisor` 接口 | `spring-ai-client-chat/.../advisor/api/StreamAdvisor.java` |
| `BaseAdvisor` 便利接口 | `spring-ai-client-chat/.../advisor/api/BaseAdvisor.java` |
| `ToolCallAdvisor` | `spring-ai-client-chat/.../advisor/ToolCallAdvisor.java` |
| `ToolCallingManager` | `spring-ai-model/.../tool/ToolCallingManager.java` |
| `DefaultToolCallingManager` | `spring-ai-model/.../tool/DefaultToolCallingManager.java` |
| `ToolExecutionResult` | `spring-ai-model/.../tool/ToolExecutionResult.java` |
| `ToolResponseMessage` | `spring-ai-model/.../chat/messages/ToolResponseMessage.java` |
| `ChatClientResponse` | `spring-ai-client-chat/.../ChatClientResponse.java` |
