# Spring AI 学习问题记录

## 1. `converter/` 结构化输出（PoJO 映射）如何使用？

- `spring-ai-model/converter/` 下的结构化输出机制是如何工作的？
- 如何将 AI 返回的文本自动映射为 Java PoJO？
- 支持哪些格式（JSON Schema、BeanOutputConverter、ListOutputConverter 等）？
- 与 `ChatClient` 的 `.entity()` 方法如何配合？

---

## 2. `spring-ai-template-st/` 与 DSPy 如何结合？DSPy 是否有 Java 对应版本？

- `spring-ai-template-st/` 基于 StringTemplate 引擎，与 `PromptTemplate` 的区别是什么？
- DSPy 是 Python 的"编程式 Prompt 优化框架"，Spring AI 是否有类似的 Prompt 优化/自动调优能力？
- Java 生态中是否存在 DSPy 的对应实现？
- Spring AI 的 Advisor + PromptTemplate 能否实现类似 DSPy 的 pipeline 思想？

---

## 3. `spring-ai-test/` 如何使用？

- `spring-ai-test/` 提供了哪些测试工具类？
- `EvaluationRequest` / `EvaluationResponse` 的使用方式？
- 如何评估 AI 输出是否"正确"（RelevancyEvaluator、FactCheckingEvaluator）？
- 是否支持与 JUnit5 集成？

---

## 4. 是否有评估 Agent 的相关组件？

- Spring AI 是否内置 Agent 评估框架（如轨迹评估、工具调用正确性评估）？
- `spring-ai-test/` 中的评估能力是否覆盖 Agent 场景（多步推理、Tool Use）？
- 社区是否有类似 LangSmith / Phoenix / RAGAS 的 Java 评估方案？
- Advisor 机制是否可用于 Agent 行为的可观测与评估？
