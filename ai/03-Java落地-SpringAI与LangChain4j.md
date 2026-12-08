# Java 落地：Spring AI 与 LangChain4j（面试版）

> Java 后端切入 AI 应用层的核心工程能力。含框架对比、Spring AI/LangChain4j 关键 API、代码示例、最小 Agent harness。
> 配套：01-核心概念、02-RAG、04-工程化与面试QA。
> 注：Spring AI / LangChain4j 迭代快，API 以你实际版本为准，此处给主流写法与思想。

## 目录
1. 为什么 Java 做 AI 应用层有优势
2. 主流框架对比
3. Spring AI 核心抽象
4. Spring AI 工具调用（@Tool）
5. Spring AI 实现 RAG
6. Spring AI 记忆 / Advisor / 流式 / MCP
7. LangChain4j 核心（AiServices）
8. LangChain4j 工具 + 记忆 + RAG
9. 手写最小 Agent harness（理解本质）
10. 选型与面试表达

---

## 1. 为什么 Java 做 AI 应用层有优势

- AI 应用层 ≠ 训练模型（那是算法岗）。应用层 = 把模型能力接进业务系统，正是后端强项。
- 你的优势：服务设计、接口编排、数据库/缓存/MQ、高并发、稳定性、权限——这些是 AI 落地生产的刚需。
- 模型能力是买来的 API，工程价值集中在 harness/工具/数据/稳定性这层，Java 生态（Spring AI/LangChain4j）让你无缝切入。
- 差异化故事：电商后端经验 + AI 应用 = "AI 圈人""智能客服""订单排查 Agent"。

---

## 2. 主流框架对比

| 框架 | 语言 | 定位 | 特点 |
|---|---|---|---|
| Spring AI | Java | Spring 官方 AI 抽象 | 与 SpringBoot 无缝，ChatClient/Advisor/VectorStore/@Tool/MCP |
| LangChain4j | Java | Java 版 LangChain | AiServices 声明式，工具/记忆/RAG/Agent 全 |
| LangChain | Python | 通用 LLM 编排 | 生态最大，组件丰富，偏脚本 |
| LangGraph | Python/JS | 图状态机编排 | 复杂 Agent/多 Agent，可控循环 |
| LlamaIndex | Python | 数据/RAG 框架 | 索引检索强 |
| AutoGen | Python | 微软多 Agent | 对话式多智能体 |
| CrewAI | Python | 角色分工多 Agent | 上手快 |
| Dify / Coze | 低代码 | 可视化编排平台 | 快速搭应用，非编码 |

- Java 岗重点讲 Spring AI + LangChain4j；了解 Python 生态便于沟通。
- Spring AI 适合"已有 Spring 体系、要生产级集成"；LangChain4j 适合"声明式快速搭 AI 服务"。

---

## 3. Spring AI 核心抽象

### 3.1 ChatModel / ChatClient
- ChatModel：底层模型抽象（OpenAiChatModel、OllamaChatModel、DashScopeChatModel 等）。
- ChatClient：流式 fluent API，推荐入口。
```java
ChatClient client = ChatClient.builder(chatModel)
    .defaultSystem("你是电商运营助手")
    .build();

String answer = client.prompt()
    .user("圈出杭州V3女性用户")
    .call()
    .content();
```

### 3.2 Prompt / Message
- Prompt = 一组 Message + 选项（ChatOptions：model/temperature/maxTokens）。
- Message 角色：SystemMessage / UserMessage / AssistantMessage / ToolResponseMessage。

### 3.3 EmbeddingModel / VectorStore
- EmbeddingModel：文本转向量。
- VectorStore：向量库抽象，实现有 SimpleVectorStore、RedisVectorStore、MilvusVectorStore、PgVectorStore、ElasticsearchVectorStore、QdrantVectorStore。
```java
vectorStore.add(List.of(new Document("退货政策...", Map.of("source","policy"))));
List<Document> hits = vectorStore.similaritySearch(
    SearchRequest.builder().query("怎么退货").topK(5).build());
```

### 3.4 文档 ETL Pipeline
- DocumentReader（读）→ DocumentTransformer（切块/清洗，TokenTextSplitter）→ DocumentWriter（写向量库）。
```java
List<Document> docs = reader.get();           // Tika/Jsoup/Markdown
List<Document> chunks = splitter.apply(docs); // 切块
vectorStore.add(chunks);                      // 入库
```

### 3.5 Advisor（拦截器链，核心设计）
- 类似 AOP，在请求前后插入逻辑：RAG、记忆、日志、安全。
- QuestionAnswerAdvisor：自动 RAG（检索注入）。
- MessageChatMemoryAdvisor：自动注入历史记忆。
- 可自定义 Advisor 实现权限/审计/限流。

---

## 4. Spring AI 工具调用（@Tool）

### 4.1 定义工具
```java
@Component
public class CrowdTools {
    private final BitmapService bitmapService;

    @Tool(description = "按标签条件圈选用户人群，返回人群ID和人数")
    public CrowdResult crowdSelect(
            @ToolParam(description = "性别 M/F") String gender,
            @ToolParam(description = "城市") String city,
            @ToolParam(description = "会员等级") int level) {
        return bitmapService.select(gender, city, level); // 真正执行你的业务
    }
}
```

### 4.2 注册给 ChatClient
```java
String answer = client.prompt()
    .user("圈出杭州V3女性用户")
    .tools(crowdTools)        // 注册工具实例
    .call()
    .content();
```
- 模型决定调 crowdSelect 并填参数 → Spring AI 执行方法 → 结果喂回模型 → 生成最终回答。
- 旧版本用 FunctionCallback / @Bean + @Description 注册 java.util.function.Function；1.0 起主推 @Tool + ToolCallback / MethodToolCallbackProvider。

### 4.3 要点
- description/参数描述决定模型选得准不准（工具描述工程）。
- 工具就是普通 Java 方法，可复用你已有的 Service——这是 Java 后端的天然优势。

---

## 5. Spring AI 实现 RAG

### 5.1 用 QuestionAnswerAdvisor（最简）
```java
ChatClient client = ChatClient.builder(chatModel)
    .defaultAdvisors(new QuestionAnswerAdvisor(vectorStore,
        SearchRequest.builder().topK(5).build()))
    .build();

String answer = client.prompt()
    .user("会员能叠加满减吗？")
    .call().content();
```
- Advisor 自动：检索 vectorStore → 把相关段落拼进 prompt → 模型生成。

### 5.2 手动 RAG（理解流程）
```java
List<Document> hits = vectorStore.similaritySearch(query);
String context = hits.stream().map(Document::getText).collect(joining("\n"));
String prompt = "仅依据以下资料回答，不足说不知道：\n" + context + "\n问题：" + query;
String answer = chatModel.call(new Prompt(prompt)).getResult().getOutput().getText();
```

### 5.3 进阶
- 自定义 Advisor 加查询改写、rerank、元数据过滤、引用标注。
- 检索器可换混合检索（ES BM25 + 向量）。

---

## 6. Spring AI 记忆 / Advisor / 流式 / MCP

### 6.1 记忆 ChatMemory
```java
ChatMemory memory = MessageWindowChatMemory.builder().maxMessages(20).build();
ChatClient client = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(memory).build())
    .build();
// 每次带 conversationId 区分会话
client.prompt().user("...").advisors(a -> a.param(CONVERSATION_ID, "u123")).call();
```
- MessageWindowChatMemory（保留最近 N 条）/ 摘要压缩需自实现。
- 持久化：JdbcChatMemoryRepository / Redis 等。

### 6.2 流式输出
```java
Flux<String> stream = client.prompt().user("...").stream().content();
```
- 基于 Reactor Flux，SSE 推前端，逐 token 显示。

### 6.3 MCP 支持
- spring-ai-starter-mcp-client / server：把应用作为 MCP client 接外部工具，或作为 server 暴露工具。
- 配置 MCP server 连接后，其工具自动注册进 ChatClient 工具集。

### 6.4 可观测
- 集成 Micrometer：token 用量、延迟、调用链埋点。

---

## 7. LangChain4j 核心（AiServices）

### 7.1 声明式 AI 服务
```java
interface Assistant {
    String chat(@MemoryId String userId, @UserMessage String msg);
}

Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .chatMemoryProvider(uid -> MessageWindowChatMemory.withMaxMessages(20))
    .tools(crowdTools)
    .build();

String answer = assistant.chat("u123", "圈出杭州V3女性");
```
- 接口无实现，动态代理自动编排：记忆注入 + 工具调用 + 模型交互。
- @SystemMessage 定义角色，@UserMessage 模板，@V 变量。

### 7.2 模型抽象
- ChatLanguageModel（同步）/ StreamingChatLanguageModel（流式，TokenStream）。
- 对接 OpenAI/Ollama/DashScope/Anthropic 等。

---

## 8. LangChain4j 工具 + 记忆 + RAG

### 8.1 工具
```java
public class CrowdTools {
    @Tool("按标签圈选人群，返回人群ID和人数")
    public CrowdResult crowdSelect(@P("性别") String gender,
                                   @P("城市") String city,
                                   @P("等级") int level) {
        return bitmapService.select(gender, city, level);
    }
}
// AiServices.builder(...).tools(new CrowdTools())
```
- @Tool 描述，@P 参数描述；自动 function calling 循环。

### 8.2 记忆
- MessageWindowChatMemory / TokenWindowChatMemory；ChatMemoryStore 持久化（内存/Redis/DB）。

### 8.3 RAG（RetrievalAugmentor）
```java
EmbeddingStore<TextSegment> store = ...; // Milvus/PgVector/InMemory
ContentRetriever retriever = EmbeddingStoreContentRetriever.builder()
    .embeddingStore(store).embeddingModel(embedding).maxResults(5).build();

RetrievalAugmentor augmentor = DefaultRetrievalAugmentor.builder()
    .contentRetriever(retriever)
    .build();

Assistant assistant = AiServices.builder(Assistant.class)
    .chatLanguageModel(model)
    .retrievalAugmentor(augmentor)   // 自动 RAG
    .build();
```
- 进阶：QueryTransformer（查询改写）、ContentAggregator（融合）、Rerank。
- 文档入库：DocumentSplitter 切块 → EmbeddingModel → EmbeddingStore.addAll。

---

## 9. 手写最小 Agent harness（理解本质）

> 不依赖框架，几十行看懂"模型决策→执行→喂回→循环"。面试能讲清这个，说明你真懂 Agent。

```java
// 工具注册表：定义权在 harness
Map<String, Tool> tools = Map.of(
    "crowd_select", new CrowdSelectTool(bitmapService),
    "read_file", new ReadFileTool()
);

// 上下文：记忆由 harness 维护
List<Message> ctx = new ArrayList<>();
ctx.add(new SystemMessage("你是运营助手，可用工具：..."));
ctx.add(new UserMessage("圈出杭州V3女性"));

int maxTurns = 10;
for (int i = 0; i < maxTurns; i++) {
    // 1. 调模型（被动，harness 发起），带工具 schema
    Response resp = llm.call(ctx, toolSchemas(tools));

    if (resp.isFinal()) {                 // finish_reason = stop
        render(resp.text());
        break;
    }
    // 2. 模型输出 tool_calls，harness 校验 + 执行
    ctx.add(resp.assistantMessage());
    for (ToolCall call : resp.toolCalls()) {
        Tool tool = tools.get(call.name());
        if (tool == null) {               // 校验：未注册拒绝
            ctx.add(toolError(call, "未知工具"));
            continue;
        }
        if (!permissionApproved(call)) {  // 控制权：权限把关
            ctx.add(toolError(call, "未授权"));
            continue;
        }
        String result = tool.execute(call.arguments()); // 真正执行
        ctx.add(new ToolMessage(call.id(), result));    // 喂回
    }
    // 3. 循环：harness 决定再调一次模型
}
```
- 这段就是 harness：循环 + 上下文 + 工具执行 + 校验 + 权限 + 停止。
- 模型只输出决策文本，执行权/控制权全在这段代码。
- Spring AI / LangChain4j 本质是把这段工程化、产品化。

---

## 10. 选型与面试表达

### 10.1 选型
- 已有 Spring 体系、要生产级集成/可观测/事务 → Spring AI。
- 想声明式快速搭 AI 服务、Agent/RAG 开箱即用 → LangChain4j。
- 复杂多 Agent 状态机编排 → 了解 LangGraph（Python），Java 侧可自研图编排。
- 二者可共存，按模块选。

### 10.2 面试加分表达
- "AI 应用层核心是 harness 工程：工具设计、上下文管理、稳定性、成本延迟控制，这正是后端强项。"
- "我用 Spring AI 把已有 bitmap 圈选 Service 注册成 @Tool，模型负责自然语言转规则，Java 负责执行与一致性。"
- "RAG 按需挂载：结构化知识用工具直查，海量非结构化文档才上向量检索，并封装成 Agent 工具。"
- "生产关注：评估（RAGAS）、可观测（token/延迟埋点）、提示注入防护、幻觉治理、限流重试幂等、成本控制。"

### 10.3 你的项目技术栈建议（AI 圈人）
- SpringBoot + Spring AI（ChatClient + @Tool + Advisor）。
- 模型：通义千问/DeepSeek/OpenAI（按成本与合规选）。
- 工具：crowd_select（bitmap）、query_tag_meta（标签元数据）、可选 knowledge_search（RAG）。
- 向量库（若需 RAG）：复用已有 ES/Redis/PG，降低运维。
- 记忆：Redis 存会话；可观测：Micrometer + 链路追踪。
- 稳定性：工具调用幂等、限流、超时重试、结果校验。

---

## 速记卡
- Java 优势：AI 应用层=接模型进业务，后端的服务/数据/稳定性是刚需，工程价值在 harness 层。
- Spring AI：ChatClient(fluent)、ChatModel、Prompt/Message、EmbeddingModel/VectorStore、文档ETL、Advisor(RAG/记忆)、@Tool、流式Flux、MCP。
- @Tool：普通 Java 方法注册成工具，description 决定模型选得准；复用已有 Service。
- Spring AI RAG：QuestionAnswerAdvisor 自动检索注入；或手动 similaritySearch+拼prompt。
- LangChain4j：AiServices 声明式接口+动态代理，@Tool/@P，ChatMemory，RetrievalAugmentor 自动RAG。
- 最小 harness：while 循环 调模型→若 tool_calls 则校验+权限+执行+喂回→再调，直到 stop/上限。
- 选型：Spring 体系生产级→Spring AI；声明式快搭→LangChain4j；复杂多Agent→LangGraph。
- 项目栈：SpringBoot+Spring AI+@Tool(bitmap圈选)+可选RAG(复用ES/Redis)+Redis记忆+Micrometer可观测。