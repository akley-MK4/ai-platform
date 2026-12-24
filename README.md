# ai-platform

面向企业级落地的 AI 应用平台：以 **AI 网关** 统一管控模型访问，以 **应用编排层** 承载 RAG、Workflow 与 Agent，以 **MCP（Model Context Protocol）** 作为标准化的工具与外部数据接入协议。

> 状态：当前仓库处于设计阶段，本文档集为架构与能力规格说明，代码尚未实现。

## 架构总览

```mermaid
flowchart TB
    Client[客户端 / 业务系统 / IDE] --> GW

    subgraph L1["L1 接入与治理层 · AI 网关"]
        GW[统一 API 入口<br/>OpenAI 兼容协议]
        GW --> Route[路由 / 故障转移 / 降级]
        GW --> Gov[限流 / 计费 / 配额]
        GW --> Sec[鉴权 / 内容安全 / 脱敏]
        GW --> Cache[精确缓存 / 语义缓存]
        GW --> Audit[审计 / 指标 / Trace]
    end

    subgraph L2["L2 应用编排与运行时层"]
        App[应用运行时<br/>会话 / 记忆 / Prompt / 评测]
        RAG[RAG 知识库]
        WF[Workflow 工作流]
        Agent[Agent 工具调用]
        App --> RAG
        App --> WF
        App --> Agent
        RAG -.可作为节点/工具.-> WF
        RAG -.可作为检索工具.-> Agent
        WF -.可作为工具.-> Agent
    end

    GW --> App
    Route --> Providers[外部模型 Provider<br/>OpenAI / Anthropic / 国内厂商 / 本地 vLLM·Ollama]

    subgraph Proto["横向能力接入 · MCP 协议层"]
        MCPC[MCP Client<br/>消费外部工具]
        MCPS[MCP Server<br/>暴露平台能力]
    end

    Agent --> MCPC
    WF --> MCPC
    MCPC --> FS[filesystem-mcp<br/>参考实现]
    MCPC --> Other[其他 MCP Server<br/>数据库 / 浏览器 / 企业内部系统]
    MCPS --> Client
```

## 核心能力

| 层次 | 定位 | 关键能力 |
| --- | --- | --- |
| **AI 网关** | 所有模型流量的唯一入口与治理面 | 多厂商协议适配、统一 OpenAI 兼容 API、智能路由与故障转移、Token 计量计费、多维限流、安全与合规、审计与可观测性、缓存 |
| **应用编排层** | 把模型能力组装为可交付的业务应用 | RAG 知识库、确定性 Workflow 编排、Agent 自主规划与工具调用，以及共享的会话/记忆、Prompt 管理、评测能力 |
| **MCP 协议层** | 工具与外部数据的标准化接入（横向能力，非平级功能层） | 平台作为 MCP Client 消费工具；作为 MCP Server 暴露平台能力；内置 `filesystem-mcp` 作为参考实现 |

## 对原始需求的修正要点

原始描述是一个合理的起点，但有三处概念层级需要校正，详见 [需求描述修订说明](docs/requirements-refinement.md)：

1. **MCP 不是与 AI 网关、编排层平级的"第三层"**：MCP 是工具接入协议，横跨网关与编排层；`filesystem-mcp` 只是其中一个 MCP Server 的具体实现/参考用例，而非全部 MCP 实现。
2. **RAG / Workflow / Agent 是三种可组合的编排范式，而非并列的功能清单**：RAG 可作为 Workflow 节点或 Agent 的检索工具，Agent 也可调用 Workflow；三者应共享统一的运行时、记忆、评测与可观测性。
3. **网关的"安全"与"审计"需要落到具体机制**：包括上游 API Key 托管与隔离、多租户鉴权、Prompt 注入与敏感信息防护、脱敏日志、按租户/应用/Key 的成本归因，以及 SSE 流式场景下的计量与审计。

## 文档索引

- [总体架构与关键决策](docs/architecture.md) — 分层视图、请求链路、横切关注点、目录结构建议
- [AI 网关设计](docs/ai-gateway.md) — 路由降级、计量计费、限流、安全、缓存、审计
- [应用编排层设计](docs/orchestration.md) — RAG、Workflow、Agent 及其组合关系
- [MCP 实现与 filesystem-mcp](docs/mcp.md) — 协议定位、双向集成、参考实现与安全边界
- [需求描述修订说明](docs/requirements-refinement.md) — 原始描述逐条对照、修正理由与补充能力
- [开发流程与分支约定](docs/development-workflow.md) — 远程仓库地址、`dev-N-<秒级时间戳>` 分支命名规则与分支登记台账

## 开发约定

- 远程仓库：<https://github.com/akley-MK4/ai-platform>
- 新修改需基于最新的 `main` 分支创建带秒级时间戳后缀的累加编号分支（`dev-1-<timestamp>`、`dev-2-<timestamp>` ...，时间戳为创建时刻的 Unix 秒级时间戳），并将分支信息登记到 [开发流程与分支约定](docs/development-workflow.md)。

## 路线图建议

| 阶段 | 目标 | 交付内容 |
| --- | --- | --- |
| P0 | 打通模型调用主链路 | AI 网关最小闭环：统一入口、Provider 适配、鉴权、限流、Token 计量与日志 |
| P1 | 补齐治理与可靠性 | 路由降级/重试熔断、缓存、内容安全、审计与可观测性看板 |
| P2 | 落地编排能力 | RAG 知识库（检索+重排）、Workflow DAG 引擎、Agent Function Calling |
| P3 | 标准化工具生态 | MCP Client/Server、filesystem-mcp 参考实现、工具权限与沙箱、评测体系 |

## License

Apache License 2.0，详见 [LICENSE](LICENSE)。
