# MuMuAINovel 核心重构学习路线（SQLite + SQLModel + FastAPI + React + Agent 技术栈）

> 目标：在不破坏现有业务能力的前提下，把当前项目重构为一个“可学习、可演进、可观测”的 Agent 化创作平台。

## 1. 当前项目速览（现状盘点）

### 1.1 技术栈现状
- 后端：FastAPI + SQLAlchemy(Async) + Alembic + PostgreSQL/SQLite 双迁移目录。
- AI层：OpenAI / Anthropic / Gemini 统一 provider 抽象。
- Agent相关：
  - 已有 MCP 插件接入（插件注册、工具发现、工具调用、缓存、健康检查）。
  - 已有 Function Calling 形态（MCP 工具转 OpenAI tools）。
  - 已有 Memory（ChromaDB + sentence-transformers），并提供章节分析与检索接口。
- 前端：React + Vite + TypeScript + Ant Design + React Router。

### 1.2 关键模块划分（你重构时最该先抓的）
- `backend/app/api/`：路由层，业务入口很全，但“胖路由”问题明显。
- `backend/app/services/`：业务和 AI 能力比较集中，适合作为“应用服务层”演进基础。
- `backend/app/models/` + `backend/app/schemas/`：ORM 与 DTO 分离，但实体规则分散。
- `backend/app/mcp/`：已实现 MCP 门面，后续可无缝对接 LangChain Tool。
- `backend/app/services/memory_service.py`：已具备 RAG 的存储与向量检索基础。

### 1.3 主要痛点（重构价值点）
1. 数据模型层：SQLAlchemy Model 与 Pydantic Schema 双维护，演化成本高。
2. 业务编排层：路由层承担过多 orchestration，导致测试困难、复用差。
3. Agent 编排层：已有工具调用，但缺少统一的“任务计划-执行-复盘”状态机。
4. 记忆层：有向量记忆，但短期记忆 / 会话记忆 / 工作记忆未统一建模。
5. 可观测性：目前日志较多，缺少统一 trace_id + agent step metrics + prompt 版本追踪。

---

## 2. 你提到的目标技术如何落地到本项目

## 2.1 SQLite + SQLModel

### 建议定位
- 开发/学习环境：SQLite（单机方便迭代，便于 demo）。
- 生产/多人：PostgreSQL（并发与可靠性）。

### SQLModel 迁移策略（避免一次性大爆炸）
- 第 1 阶段：新增 `domain_v2` 模块，仅把**新功能**用 SQLModel 写。
- 第 2 阶段：把核心聚合（Project、Chapter、Character、Memory）迁移到 SQLModel。
- 第 3 阶段：保留 Alembic，逐步替换旧 ORM 模型。

> 关键点：SQLModel 仅解决“模型一致性”问题，不直接解决“架构分层”问题；仍需 Service/Repository 解耦。

## 2.2 FastAPI 后端分层建议

推荐目录（渐进式）

```text
backend/app/
  api/                 # HTTP 层（只做参数校验+调用应用服务）
  application/         # 用例编排层（chapter_generate, plan_execute 等）
  domain/              # 领域模型与规则（实体、值对象、领域服务）
  infrastructure/      # DB、LLM、Vector、MCP、外部API适配
  agent/               # Agent runtime（state, planner, executor, replan）
```

## 2.3 React 前端重构方向
- 页面继续保留 React Router，但新增：
  - `features/agent-console/`：显示 Plan/Execute/Replan 时间线。
  - `features/memory-panel/`：短期记忆 + 检索记忆可视化。
  - `features/tool-call-trace/`：函数调用日志、入参、结果、耗时。
- 状态管理建议：用 Zustand 按 feature store 切分，不要全局大 store。

## 2.4 LangChain + MCP + Skills

### 一句话架构
- MCP 负责“工具协议与工具源接入”。
- LangChain 负责“代理执行框架与链式编排”。
- Skills 负责“可复用的任务模板与策略包”。

### 建议做法
1. 写一个 `MCPToolAdapter`：把当前 MCP facade 返回的工具转 LangChain Tool。
2. 写一个 `SkillRegistry`：从文件系统加载 skill（YAML/Markdown + metadata）。
3. 让 Agent 可动态选择 skill（按 task type + user intent）。

## 2.5 RAG（学习版可落地方案）
- 数据层：
  - 文档块（章节、设定、角色档案）
  - 向量索引（Chroma）
  - 元数据（project_id, chapter_no, memory_type, timestamp）
- 检索层：
  - Query Rewriting
  - Hybrid Recall（向量 + 关键词）
  - Rerank（可选，先不做也行）
- 生成层：
  - 将检索证据转为“可引用上下文块”
  - 强制输出“依据片段ID”，避免幻觉

## 2.6 Function Call / Memory / ReAct / Plan-Execute-Replan

建议按“3层记忆 + 2级循环”实现：

### 记忆分层
- Working Memory（当前任务上下文，内存态）
- Episodic Memory（会话历史，结构化存储）
- Semantic Memory（长期知识，向量库）

### 执行循环
- 外循环（Plan-Execute-Replan）
  1. Plan：拆任务成 steps
  2. Execute：逐步执行（可工具调用）
  3. Replan：根据失败/新信息重规划
- 内循环（ReAct）
  - Thought(可隐藏) -> Action(tool call) -> Observation -> Next

---

## 3. 建议你分 4 个迭代来重构（最稳）

## 迭代 A：架构清理（1~2周）
- 增加 application 层，抽离胖路由。
- 建立统一 `UseCaseResult` 与错误码体系。
- 每个接口引入 request_id 与 structured log。

**验收标准**
- 新增或改动接口不再在路由里直接写复杂业务。

## 迭代 B：Agent Runtime MVP（2周）
- 新建 `agent/runtime.py`：
  - planner
  - executor
  - replanner
  - state_store
- 先接 2~3 个真实工具（章节检索、角色查询、MCP web search）。

**验收标准**
- 前端可看到 step-by-step 执行轨迹。

## 迭代 C：Memory + RAG 升级（2周）
- 把章节分析产物统一进“记忆事件模型”。
- 提供 `/agent/retrieve-context` 接口与证据链输出。
- 增加“记忆写入策略”（何时写、写什么、如何压缩）。

**验收标准**
- 生成内容可以追溯引用来源。

## 迭代 D：SQLModel 迁移与收口（2~4周）
- 核心实体逐步迁移。
- 编写数据迁移脚本和回滚预案。
- 保持 API contract 不变，优先内部替换。

**验收标准**
- 旧模型可逐步下线，关键业务无回归。

---

## 4. 你可以直接开工的“最小可行重构清单”

1. 新增 `backend/app/agent/` 目录与 runtime 基础骨架。
2. 新增 `backend/app/application/`，先迁移一个用例（例如章节生成）。
3. 新增 `backend/app/infrastructure/tools/mcp_tool_adapter.py`。
4. 给章节生成接口增加：
   - `plan_id`
   - `steps`
   - `tool_calls`
   - `memory_writes`
5. 前端增加一个 Agent Console 页面，实时展示执行轨迹。

---

## 5. 学习优先级建议（避免知识点太散）

1. **先掌握 Function Calling 与 Tool Schema 设计**（最关键）
2. 再做 **Plan-Execute-Replan 状态机**（把“智能”变可控）
3. 然后做 **Memory 分层与写入策略**（决定上限）
4. 最后再做 **LangChain 深度整合**（框架是放大器，不是起点）

---

## 6. 给你的重构原则（务必坚持）

- 小步迁移，避免重写一切。
- 每次只替换一个“核心路径”。
- 所有 Agent 输出都要可追踪（步骤、工具、证据、记忆）。
- API 先兼容再升级，保证前端持续可用。

---

## 7. 下一步建议（我建议你从这里开始）

如果你愿意，我下一步可以直接给你产出：
1. **项目的 V2 目录结构草案（可直接创建）**。
2. **Agent Runtime 的最小代码骨架**（Plan/Execute/Replan + ReAct + function call）。
3. **SQLite + SQLModel 的第一批实体迁移模板**（Project/Chapter/Memory）。
4. **前端 Agent Console 页面原型（React + Antd）**。

