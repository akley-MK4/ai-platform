# 总体架构与关键决策

## 1. 设计目标

- **统一收敛**：所有大模型调用经过单一入口，避免各业务系统各自管理厂商 API Key 与协议差异。
- **可治理**：成本、配额、限流、安全、审计在治理面统一生效，而非散落在应用层。
- **可组合**：RAG、Workflow、Agent 以标准化能力单元组合，复用同一运行时与工具集。
- **开放兼容**：上游兼容主流模型厂商及本地推理服务；下游兼容 OpenAI API 与 MCP 协议。
- **安全可控**：多租户隔离、最小权限、敏感数据脱敏、工具调用可审计可中断。

## 2. 逻辑分层

```mermaid
flowchart LR
    subgraph Access["接入层"]
        API[REST / SSE API]
        Console[控制台 / CLI]
    end

    subgraph Gateway["L1 AI 网关（治理面）"]
        direction TB
        G1[协议适配与模型注册表]
        G2[鉴权 · 租户隔离 · 密钥托管]
        G3[路由 · 故障转移 · 降级]
        G4[限流 · 配额 · 计量计费]
        G5[缓存 · 内容安全 · 审计]
    end

    subgraph Orchestration["L2 应用编排与运行时"]
        direction TB
        O1[应用运行时：会话 / 记忆 / Prompt / 评测]
        O2[RAG 知识库]
        O3[Workflow 引擎]
        O4[Agent 运行时]
    end

    subgraph Protocol["横向协议层：MCP"]
        M1[MCP Client：消费工具]
        M2[MCP Server：暴露平台能力]
    end

    subgraph Providers["模型供给"]
        P1[公有云厂商 API]
        P2[本地推理 vLLM / Ollama]
    end

    subgraph Infra["基础设施"]
        DB[(关系型 metadata)]
        VEC[(向量数据库)]
        MQ[(消息队列 / 事件)]
        OBJ[(对象存储)]
        OBS[(日志 / 指标 / Trace)]
    end

    API --> Gateway
    Console --> Gateway
    Gateway --> Orchestration
    Gateway --> Providers
    Orchestration --> M1
    M1 --> M2
    Orchestration --> DB & VEC & MQ & OBJ
    Gateway --> OBS
    Orchestration --> OBS
```

### 层次职责边界

| 层 | 负责 | 不负责 |
| --- | --- | --- |
| **AI 网关** | 协议归一、模型路由、配额限流、Token 计量、凭证托管、缓存、内容安全、审计 | 业务逻辑、多步任务编排、知识库管理 |
| **应用编排层** | 应用状态、上下文组装、检索策略、DAG 执行、Agent 决策循环、工具调度 | 上游厂商协议细节、厂商密钥管理、全局配额 |
| **MCP 协议层** | 工具/资源的发现、描述、调用与权限边界 | 模型推理、应用状态管理 |

> 关键原则：**编排层不直接持有厂商 API Key，也不直连厂商 API**；所有模型调用一律经 AI 网关，以保证计量、限流、审计无死角。

## 3. 核心请求链路

### 3.1 直接模型调用（透传）

```mermaid
sequenceDiagram
    participant C as 业务系统
    participant G as AI 网关
    participant P as 模型 Provider
    C->>G: POST /v1/chat/completions (API Key, model=alias)
    G->>G: 鉴权 → 限流 → 缓存查命中 → 路由选端点
    G->>P: 统一协议转换 + 注入上游凭证
    P-->>G: 响应（流式 SSE 或非流式）
    G->>G: Token 计量 → 计费记账 → 审计落盘
    G-->>C: 响应（带 request-id / 用量头）
```

### 3.2 RAG 问答

```mermaid
sequenceDiagram
    participant C as 客户端
    participant O as 应用运行时
    participant R as RAG 检索
    participant G as AI 网关
    C->>O: 提问（app_id, session_id, query）
    O->>R: 查询改写 → 混合检索 → 重排 → 权限过滤
    R-->>O: Top-K 片段 + 引用来源
    O->>O: 组装 Prompt（模板 + 上下文 + 历史）
    O->>G: 调用 LLM（生成）
    G-->>O: 生成结果 + 用量
    O-->>C: 答案 + 引用溯源
```

### 3.3 Agent + MCP 工具调用

```mermaid
sequenceDiagram
    participant C as 客户端
    participant A as Agent 运行时
    participant G as AI 网关
    participant M as MCP Client / Server
    loop 直至完成或达到最大步数
        A->>G: LLM 推理（携带工具 Schema）
        G-->>A: 工具调用请求 / 最终答案
        opt 需要调用工具
            A->>A: 策略校验（白名单 / 参数 / 人工确认）
            A->>M: tools/call（如 filesystem-mcp）
            M-->>A: 工具结果 / 错误
            A->>A: 结果归一化并写入上下文
        end
    end
    A-->>C: 最终答案 + 执行轨迹 Trace
```

## 4. 关键设计决策

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| 网关对外协议 | 以 OpenAI Chat Completions / Responses 兼容为主，逐步支持 Anthropic Messages 等 | 降低业务迁移成本，生态工具开箱即用 |
| 模型标识 | 使用**模型别名 + 模型注册表**（`alias → provider/model/endpoint`） | 支持无缝切换厂商、灰度与降级，业务不感知底层变更 |
| 上游凭证 | 平台集中托管加密存储，仅由网关注入；业务侧只持有平台 API Key | 防止凭证泄露，实现成本与权限按租户归因 |
| 流式响应 | 全链路 SSE 透传，在流结束时汇总真实用量；异常时返回可读错误帧 | 兼顾交互体验与准确计费；需处理客户端断连取消 |
| 状态与持久化 | 会话、Workflow 执行状态、审计与计量持久化；向量与文档分离存储 | 支持断点续跑、故障恢复与独立扩缩容 |
| 租户隔离 | 租户级数据隔离 + 资源配额 + 工具权限策略，逻辑隔离起步、高敏场景可选物理隔离 | 平衡成本与合规 |
| MCP 集成方式 | 平台内置 MCP Client 消费工具；同时提供平台能力的 MCP Server 端点 | 既复用生态工具，也允许外部 IDE/客户端复用平台能力 |
| 可观测性 | 统一 `trace_id` / `request_id` 贯穿网关、编排与工具调用 | 定位延迟、成本与失败根因 |

## 5. 核心领域实体

- **Tenant（租户）**：资源与账单归属边界。
- **App（应用）**：编排层逻辑单元，绑定知识库、Workflow/Agent 配置与 Prompt。
- **API Key / Principal（凭证与主体）**：认证与授权主体，关联租户与配额。
- **Model Alias / Provider / Endpoint**：模型注册表三元组，承载路由与降级策略。
- **Usage Record（计量记录）**：一次模型调用的输入/输出/缓存 Token、耗时、成本、状态。
- **Knowledge Base / Document / Chunk**：RAG 知识资产及其权限标签。
- **Run / Step（执行与步骤）**：Workflow 或 Agent 的一次执行实例与轨迹。
- **MCP Server / Tool**：工具注册表与权限声明。

## 6. 建议目录结构（规划）

```text
ai-platform/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── ai-gateway.md
│   ├── orchestration.md
│   ├── mcp.md
│   └── requirements-refinement.md
├── gateway/               # AI 网关服务
├── orchestration/         # 应用运行时、RAG、Workflow、Agent
├── mcp/                   # MCP Client / Server 与内置工具
│   └── servers/filesystem-mcp/
├── configs/               # 模型注册表、路由与策略配置示例
└── deploy/                # 部署与本地启动配置
```

## 7. 非功能性要求（建议基线）

- **可用性**：网关无状态多副本部署，单 Provider 故障通过故障转移不中断业务。
- **延迟**：网关自身额外开销（P95）控制在数十毫秒级；缓存命中显著降低首 Token 延迟（TTFT）。
- **正确性**：流式与非流式计量一致；降级与重试不得造成重复计费或重复副作用。
- **安全**：敏感字段（Prompt、回答、文件内容）在日志与 Trace 中默认脱敏；工具调用遵循最小权限。
- **合规**：请求与工具调用可追溯，支持按租户导出审计与账单数据。
