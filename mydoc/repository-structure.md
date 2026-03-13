# Spring AI 仓库结构概览

## 仓库总体层次

```
spring-ai/
├── 核心抽象层
├── 模型实现层
├── 向量存储层
├── 应用功能层
└── 基础设施层
```

---

## 核心抽象层

### `spring-ai-model/`
最核心的抽象模块，定义了所有 AI 能力的接口：
- `chat/` — `ChatModel`、`ChatClient` 等聊天接口
- `embedding/` — `EmbeddingModel` 嵌入向量接口
- `image/` — 文生图接口
- `audio/` — 语音转文字、文字转语音
- `moderation/` — 内容审核接口
- `tool/` — Function Calling / Tool Use 机制
- `converter/` — 结构化输出（PoJO 映射）

### `spring-ai-commons/`
通用工具与 ETL 管道：
- `document/` — `Document` 是核心数据单元（文本 + 元数据）
- `reader/` — 文档读取接口（`DocumentReader`）
- `transformer/` — 文档转换器（`DocumentTransformer`）
- `writer/` — 文档写入接口（存入向量库）
- `tokenizer/` — Token 计数
- `observation/` — Micrometer 可观测性

### `spring-ai-client-chat/`
高级 `ChatClient` Fluent API 实现（类似 `WebClient` 的链式调用）

---

## 模型实现层

### `models/`（21 个子模块）
每个子模块对应一个 AI 提供商：

| 子模块 | 提供商 |
|--------|--------|
| `spring-ai-openai` | OpenAI / ChatGPT |
| `spring-ai-anthropic` | Anthropic / Claude |
| `spring-ai-ollama` | Ollama (本地模型) |
| `spring-ai-google-genai` | Google Gemini |
| `spring-ai-azure-openai` | Azure OpenAI |
| `spring-ai-bedrock-converse` | AWS Bedrock |
| `spring-ai-deepseek` | DeepSeek |
| `spring-ai-mistral-ai` | Mistral |
| `spring-ai-vertex-ai-gemini` | Vertex AI |
| `spring-ai-transformers` | 本地 ONNX 模型 |
| ... | 其他 |

---

## 向量存储层

### `vector-stores/`（24 个子模块）
覆盖主流向量数据库：PGVector、Redis、Chroma、Milvus、Pinecone、Qdrant、Elasticsearch、MongoDB Atlas、Neo4j、Weaviate 等

### `spring-ai-vector-store/`
向量存储的核心接口：`VectorStore`

---

## 应用功能层

### `spring-ai-rag/`
RAG（检索增强生成）管道：
- `rag/` — Query 转换、文档检索、上下文增强的完整流程

### `advisors/`
Advisor 拦截器机制（AOP 思想应用于 AI 请求）：
- `spring-ai-advisors-vector-store` — RAG Advisor（自动检索注入上下文）

### `document-readers/`
文档读取器实现：PDF、Markdown、HTML（Jsoup）、Tika（通用格式）

### `mcp/`
MCP（Model Context Protocol）支持：
- `transport/` — MCP 传输层
- `mcp-annotations/` — 注解驱动开发

---

## 基础设施层

### `auto-configurations/`
Spring Boot AutoConfiguration，分为：
- `common/` — 公共自动配置
- `models/` — 各模型的自动配置
- `vector-stores/` — 各向量库的自动配置

### `spring-ai-spring-boot-starters/`
各模型和向量库对应的 Spring Boot Starter（用于 `pom.xml` 依赖）

### `spring-ai-retry/`
统一的重试机制（基于 Spring Retry）

### `spring-ai-bom/`
BOM（依赖版本管理），统一管理所有子模块版本

### `spring-ai-template-st/`
StringTemplate 模板引擎支持（用于 Prompt 模板）

### `spring-ai-test/`
AI 评估测试工具（防幻觉、输出评估）

---

## 关键设计思想

```
用户代码
   ↓
ChatClient (Fluent API)  ←→  Advisor 链（拦截/增强）
   ↓
ChatModel 接口（抽象）
   ↓
具体实现（OpenAI / Claude / Ollama / ...）
```

- **接口与实现分离**：核心逻辑在 `spring-ai-model`，实现在 `models/` 各子模块
- **Advisor 模式**：类似 Spring AOP，在请求/响应前后做增强（记忆、RAG、日志等）
- **ETL 管道**：`DocumentReader → DocumentTransformer → VectorStore` 三段式文档处理
- **AutoConfiguration**：零配置接入，只需加 Starter 依赖和配置 API Key
