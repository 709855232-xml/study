# AI Agent 核心概念（面试版）

> 面向 Java 后端转 AI 应用层。每题按"可背诵要点 + 追问展开"组织。
> 配套：02-RAG、03-Java落地、04-工程化与面试QA。

## 目录
1. 大模型（LLM）基础
2. Agent 是什么 / 与 Chatbot 区别
3. Agent 四大组件与 harness
4. 决策权 vs 控制权（高频追问）
5. Function Calling / Tool Use
6. 工具的定义权 vs 选择权
7. MCP 协议
8. Agent 推理范式（ReAct / Plan-and-Execute）
9. Memory 记忆
10. Multi-Agent 多智能体
11. LLM / RAG / Agent 三者关系

---

## 1. 大模型（LLM）基础

### 1.1 LLM 是什么、怎么工作
- Large Language Model，基于 Transformer 的神经网络，海量文本预训练。
- 本质是"预测下一个 token"的自回归生成：给上文，逐 token 生成最可能的下文。
- 不是"检索答案"，而是"生成最像答案的文本"——这是幻觉的根源。
- 训练三阶段：预训练（学语言/知识）→ SFT 监督微调（学指令跟随）→ RLHF/DPO（对齐人类偏好）。

### 1.2 必懂概念
- Token：文本最小单位，中文约 1-2 token/字，计费与长度按 token。
- 上下文窗口 Context Window：一次能处理的最大 token（128K/200K/1M），超出装不下。
- 幻觉 Hallucination：一本正经编造事实，因生成式而非检索式。
- Temperature：采样随机性，0 趋确定（适合代码/抽取），高值趋发散（适合创意）。
- Top-p / Top-k：核采样/截断采样，控制候选词范围。
- 知识截止：知识停在训练时刻，不知实时/私有数据。
- 涌现能力：规模到一定程度出现推理、few-shot 等能力。

### 1.3 Transformer 关键点（了解即可，应用层不深问）
- Self-Attention：让每个 token 关注序列中相关 token，捕捉长距离依赖。
- 多头注意力、位置编码、FFN、残差+LayerNorm。
- Decoder-only（GPT 系）自回归生成；Encoder-only（BERT）理解；Encoder-Decoder（T5）转换。
- KV Cache：推理缓存历史 key/value 避免重复计算，长上下文显存大户。

### 1.4 能力边界（决定为什么需要 RAG/Agent）
1. 不知私有/实时信息；2. 会幻觉；3. 上下文有限；4. 只会"说"不会"做"。
- RAG 补 1/2/3（知识注入），Agent/工具补 4（行动能力）。

### 1.5 Prompt Engineering
- 技巧：明确角色/任务/格式、Few-shot 示例、Chain-of-Thought（让模型分步推理）、输出约束（JSON Schema）。
- 系统提示词 System Prompt：定义行为/边界/工具使用规则。
- 注意：Prompt 注入攻击（用户输入篡改指令），需隔离与校验。

---

## 2. Agent 是什么 / 与 Chatbot 区别

### 2.1 定义
- Agent（智能体）：以 LLM 为决策大脑，配工具调用 + 规划 + 记忆 + 循环执行，能自主完成多步任务的系统。
- 核心特征：给目标 → 自己感知、规划、行动、观察、修正，直到达成。

### 2.2 Agent vs Chatbot
- Chatbot：一问一答，被动响应，单轮生成。
- Agent：目标驱动，多轮自主循环，能调工具改变外部世界。
- 一句话：Chatbot 是"会说话"，Agent 是"会干活"。

### 2.3 Agent vs 传统自动化/工作流
- 传统工作流：路径写死，确定性。
- Agent：路径由模型动态决策，应对不确定任务，灵活但需控制风险。
- 工程上常混合：确定流程用工作流，需判断的节点交给 Agent。

---

## 3. Agent 四大组件与 harness

### 3.1 四大组件
```
Agent = LLM（大脑/决策） + Harness（编排/执行/控制） + Tools（手脚/能力） + Memory（上下文/记忆）
```

### 3.2 harness 是什么
- agent harness / runtime / scaffolding：包裹 LLM 的编排程序。
- 职责：组装上下文、调 LLM API、解析工具调用、真正执行工具、把结果喂回、管理循环、权限/预算/停止、流式输出、上下文压缩。
- 本质：一段 while 循环 + 上下文管理 + 工具执行 + 控制逻辑的工程代码（Java 能写）。

### 3.3 harness vs Agent（高频混淆）
- 不是并列，是部分 vs 整体：harness 是 Agent 的编排层组件。
- Agent 是跑起来的完整系统；harness 是其中那层代码。
- 只有 LLM 无 harness = 聊天 API；只有 harness 无 LLM = 普通脚本；合体才是 Agent。
- 日常口语"agent"常指那个可交互程序，而其代码量主体就是 harness，故感觉一样。

### 3.4 核心认知（必背）
- 模型本身不执行任何操作，只输出文本（含"我要调某工具"的结构化文本）。
- 真正读文件/写代码/跑命令的是 harness。
- 模型无状态，每次调用重发完整上下文；"记忆"由 harness 维护的消息列表实现。

---

## 4. 决策权 vs 控制权（高频追问）

### 4.1 谁指挥谁
- 不是单向指挥，是协作循环。
- 决策权在 LLM：决定"干什么"（选哪个工具、传什么参数、下一步方向）。
- 控制权/执行权在 harness：决定"何时调模型、喂什么上下文、能不能执行、何时停"。
- 准确表述：harness 驱动 LLM，LLM 引导 harness。

### 4.2 两个方向
- LLM→harness（意图流）：模型输出 tool_call，harness 才知道干嘛；harness 无智能。
- harness→LLM（控制流）：模型完全被动，只有被调用才输出；不能自执行、不能自触发下一轮；harness 可否决（权限/预算/轮数）。

### 4.3 Java 控制流类比
- harness 是 main() 循环（主动驱动），LLM 是被调用的无状态函数（被动响应）。
- main 控制流在 harness，但每步往哪走取决于函数返回值（LLM 决策）。

### 4.4 比喻
- LLM 是导航（定路线），harness 是司机+车（执行+控制+可否决）。导航不会自己开车，司机没导航不知往哪开。

---

## 5. Function Calling / Tool Use

### 5.1 机制
- 开发者把工具以 JSON Schema 声明（name/description/parameters）放进请求 tools 字段。
- 模型据此输出结构化 tool_call（工具名 + 参数 JSON），而非自然语言。
- harness 解析 → 执行真实代码 → 结果作为 tool 消息喂回 → 模型继续。
- API 返回 finish_reason=tool_calls 表示要调工具；=stop 表示生成最终回答。

### 5.2 消息角色
- system（行为说明）/ user（用户）/ assistant（模型输出，含 tool_calls）/ tool（工具执行结果）。

### 5.3 为什么需要
- 让模型突破"只会说"，获取实时/私有数据、操作外部系统、执行精确计算（模型算数不可靠，交给工具）。

### 5.4 并行工具调用
- 模型一次可输出多个 tool_calls，harness 可并行执行提升效率（无依赖时）。

### 5.5 工具描述工程
- description 写得好坏直接影响模型选得对不对、参数填得准不准。
- 参数用 enum/required/描述约束，减少幻觉调用。

---

## 6. 工具的定义权 vs 选择权

### 6.1 核心区分（必背）
- "有哪些工具可用" = harness/开发者预先注册定义，不是 LLM 决定。
- "这次调哪个、传什么参数" = LLM 决定。
- 定义权在 harness，选择权在 LLM，执行权在 harness。

### 6.2 工具三类来源
1. 内置工具：harness 自带（read_file/write_file/run_command/grep/web_search）。
2. MCP 工具：外部 MCP server 注册接入（数据库/浏览器/第三方）。
3. 自定义工具/Function：开发者代码注册的函数（如你的 bitmap 圈人工具）。

### 6.3 模型不能做什么
- 不能凭空发明工具、不能改工具实现、不能调未注册工具。
- harness 校验：工具名在不在注册表、参数符不符 schema，不符则拒绝（防幻觉调用）。

### 6.4 比喻
- harness 是餐厅（定菜单+开厨房），LLM 是顾客（看菜单点菜）。不能点菜单外的菜，不能自己进厨房。

---

## 7. MCP 协议

### 7.1 是什么
- Model Context Protocol，Anthropic 提出的开放协议，标准化"模型/Agent 如何接入外部工具与数据源"。
- 类比 AI 世界的"USB 接口"：统一插头，工具即插即用。

### 7.2 解决什么
- 没有 MCP 前：每个工具/每个框架都要单独写适配，碎片化、重复造轮子。
- MCP 后：工具方实现一次 MCP server，任何支持 MCP 的 client（Claude Code/Cursor/各类 Agent）都能用。

### 7.3 架构
- MCP Host（如 Claude Code）→ MCP Client（协议客户端）→ MCP Server（提供工具/资源/提示）。
- 传输：stdio（本地进程）/ HTTP+SSE（远程）。
- 三大能力：Tools（可调用工具）、Resources（可读数据）、Prompts（模板）。

### 7.4 与 Function Calling 关系
- Function Calling 是模型层"输出结构化调用"的能力。
- MCP 是工具层"如何标准化提供/发现工具"的协议。
- MCP server 的工具最终仍以 function calling 形式暴露给模型；二者互补不冲突。

### 7.5 工程价值
- 工具生态复用、解耦、可插拔；企业可把内部系统封装成 MCP server 供多 Agent 共用。

---

## 8. Agent 推理范式

### 8.1 ReAct（Reasoning + Acting）
- 边推理边行动：Thought（想）→ Action（调工具）→ Observation（看结果）→ 循环。
- 优点：灵活、可解释、能根据反馈修正；缺点：步数多、token 成本高、可能绕圈。
- Claude Code/Codex 写代码就是 ReAct。

### 8.2 Plan-and-Execute
- 先整体规划出步骤列表，再逐步执行（执行中可重规划）。
- 优点：目标清晰、减少绕圈；缺点：计划可能脱离实际，需动态调整。

### 8.3 其他
- Reflexion：执行后自我反思总结，改进下一次。
- Tree-of-Thoughts：多路径探索+回溯（复杂推理）。
- Router/分类分发：先判断任务类型再路由到子流程。

### 8.4 停止条件
- 模型判断完成（finish_reason=stop）/ 达最大轮数 / token 预算耗尽 / 超时 / 需用户介入。
- harness 强制设上限防失控死循环。

---

## 9. Memory 记忆

### 9.1 短期记忆
- 当前会话上下文（消息列表），受窗口限制。
- 管理：滑动窗口（保留最近 N 轮）、Token 窗口、摘要压缩（compaction，把早期对话总结）。

### 9.2 长期记忆
- 跨会话持久化：向量库（语义检索历史）、数据库/文件（结构化事实）、知识图谱。
- 写入：对话结束抽取关键信息存储；读取：相关时检索注入上下文。

### 9.3 为什么需要
- 模型无状态、窗口有限；长任务/多会话需外部记忆维持连贯。

### 9.4 工程坑
- 长会话压缩后"忘"早先细节；记忆检索不准引入噪声；记忆污染（错误信息被长期保存）。

---

## 10. Multi-Agent 多智能体

### 10.1 为什么
- 单 Agent 上下文/能力有限；复杂任务分工协作更清晰、可并行、可专精。

### 10.2 协作模式
- Supervisor/Orchestrator：主 Agent 规划分发，子 Agent 执行汇报。
- 流水线 Pipeline：角色顺序接力（规划→编码→审查→测试）。
- 辩论/投票：多 Agent 互相质疑提升可靠性。
- 层级 Hierarchical：多层管理。

### 10.3 框架
- LangGraph（图编排）、AutoGen（微软，对话式多 Agent）、CrewAI（角色分工）、MetaGPT。

### 10.4 代价与权衡
- 成本翻倍、延迟增加、协调复杂、错误传播；不是越多越好，简单任务单 Agent 足够。
- 面试加分：能讲"何时该拆多 Agent、何时不该"。

---

## 11. LLM / RAG / Agent 三者关系

### 11.1 定位
- LLM：大脑（会思考会说话，但失忆/与世隔绝/不会动手）。
- RAG：外挂知识库（答得准、有依据、防幻觉）。
- Agent：手脚+自主性（多步把活干完）。

### 11.2 正交关系（重要）
- RAG 解决"知识注入"，Agent 解决"自主行动"，二者正交，可独立可组合。
- 纯 RAG 无 Agent：知识库问答客服。
- 纯 Agent 无 RAG：写代码/圈人/自动化（靠工具拿结构化信息）。
- Agent + RAG：既行动又查海量知识（RAG 常封装成 Agent 的一个检索工具）。

### 11.3 何时需要 RAG（判断标准）
- 信息少量/结构化/知道去哪拿 → 工具直读（read_file/查DB），不需 RAG。
- 信息海量/非结构化/不知哪段相关/按语义找 → 上 RAG。
- 别为"显得有 AI 含量"硬塞 RAG，按需选型讲清权衡才是加分项。

### 11.4 一句话
- LLM 是基础能力，RAG 是知识增强，Agent 是行动编排；成熟 AI 应用常是"Agent 框架里嵌 RAG，底层调 LLM"。

---

## 速记卡
- LLM：Transformer 自回归生成下一 token，会幻觉、知识截止、上下文有限、只会说不会做。
- Agent：LLM+harness+tools+memory，目标驱动多轮自主循环。
- harness：编排循环代码，掌握控制权/执行权；模型只输出文本不执行。
- 决策权 LLM，控制权 harness；harness 驱动 LLM，LLM 引导 harness。
- Function Calling：模型输出结构化 tool_call，harness 执行喂回。
- 工具定义权 harness，选择权 LLM；模型不能造工具/调未注册工具。
- MCP：标准化接工具的协议，AI 的 USB；与 function calling 互补。
- ReAct：想→做→看→循环；Plan-and-Execute：先规划后执行。
- Memory：短期上下文+长期向量/DB；模型无状态，记忆靠 harness。
- RAG 与 Agent 正交：知识注入 vs 自主行动；RAG 可做成 Agent 的一个工具。