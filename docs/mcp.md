# MCP 实现与 filesystem-mcp

## 1. 概念澄清与修正

原始描述第 3 条为"MCP 实现：filesystem-mcp"，这里有两处需要校正：

1. **MCP 不是与 AI 网关、应用编排层平级的"第三层功能"**。MCP（Model Context Protocol）是 AI 应用与外部数据源、工具之间的**开放通信协议**，作用是把工具接入标准化。它横向贯穿编排层（作为工具消费方）与网关/治理面（作为策略与审计面）。
2. **`filesystem-mcp` 不是"MCP 的全部实现"，而是众多 MCP Server 中的一个具体参考实现**（对应官方 `@modelcontextprotocol/server-filesystem`），提供受控目录内的文件读写与检索能力。它适合作为平台验证 MCP 接入、权限隔离与审计能力的首个内置工具服务器。

因此更准确的定位是：

> **MCP 集成层**：平台同时作为 **MCP Client**（消费外部工具）与 **MCP Server**（把平台能力暴露给第三方客户端），并以 `filesystem-mcp` 作为首个内置/参考 MCP Server 实现。

## 2. MCP 协议要点

- **架构**：Client–Server 模型，一个 Client 可连接多个 Server；Server 通过 `initialize` 声明能力（Capabilities）。
- **核心原语**：
  - `tools`：可调用的函数（带 JSON Schema 入参定义），由模型/应用决定调用；
  - `resources`：只读数据与上下文（URI 寻址）；
  - `prompts`：可复用的提示词模板。
- **消息格式**：JSON-RPC 2.0，包含 `tools/list`、`tools/call`、`resources/list`、`resources/read` 等方法。
- **传输**：`stdio`（本地进程，适合本地文件/命令行工具）与 `Streamable HTTP`（远程服务，支持多客户端与鉴权）；旧的 HTTP+SSE 传输逐步由 Streamable HTTP 替代。
- **安全边界**：MCP 协议本身不提供完整鉴权与沙箱，必须由平台侧补齐租户隔离、工具授权、参数校验、执行隔离与审计。

## 3. 平台集成架构

```mermaid
flowchart LR
    subgraph Platform["ai-platform"]
        Agent[Agent 运行时]
        WF[Workflow 引擎]
        Policy[工具策略 / 权限 / 审计]
        Client[MCP Client 管理器]
        Server[MCP Server 端点<br/>/mcp]
        Agent --> Policy --> Client
        WF --> Policy --> Client
        Server --> Policy
    end

    Client -->|stdio / Streamable HTTP| FS[filesystem-mcp]
    Client -->|Streamable HTTP| Ext[外部 MCP Server<br/>DB / 浏览器 / 企业系统]
    IDE[外部 IDE / 客户端] -->|Streamable HTTP| Server
    Server -.暴露平台能力.-> RAG[RAG 检索]
    Server -.暴露平台能力.-> Models[模型调用（经网关）]
    Server -.暴露平台能力.-> WF
```

### 3.1 平台作为 MCP Client

- **连接管理**：维护 MCP Server 注册表与连接生命周期，支持 stdio 进程与远程 HTTP 服务；按租户/应用声明可用 Server。
- **工具发现与注册**：启动时拉取 `tools/list`，将工具 Schema 归一化后纳入平台工具注册表，供 Agent/Workflow 使用。
- **统一治理**：所有 `tools/call` 经过策略层做授权、参数校验、超时控制、人工确认与审计，不把原始工具凭证暴露给模型。

### 3.2 平台作为 MCP Server

将平台能力以 MCP 协议暴露给外部客户端（IDE、桌面客户端、第三方 Agent）：

- `tools`：`rag_search`、`workflow_run`、`chat_completion`（经 AI 网关）等；
- `resources`：知识库文档列表、应用配置等只读资源；
- `prompts`：平台管理的 Prompt 模板；
- 鉴权与限流：复用平台 API Key / OIDC，调用计量同样经过 AI 网关。

## 4. filesystem-mcp 参考实现

### 4.1 能力范围

基于官方 `@modelcontextprotocol/server-filesystem`，在**显式允许的目录白名单**内提供文件操作：

| 工具 | 说明 |
| --- | --- |
| `list_allowed_directories` | 列出允许访问的目录 |
| `list_directory` / `list_directory_with_sizes` | 列出目录内容 |
| `read_file` / `read_multiple_files` | 读取文本文件内容 |
| `write_file` / `edit_file` | 写入或编辑文件 |
| `create_directory` / `move_file` | 创建目录、移动/重命名 |
| `search_files` | 按名称模式递归查找 |
| `get_file_info` | 查看文件元数据 |

### 4.2 部署形态

- **stdio（本地/单租户）**：由平台以子进程方式拉起，传入允许目录参数；进程生命周期与租户会话绑定，适合本地开发与隔离执行。
- **Streamable HTTP（服务化）**：部署为独立受限容器，通过挂载卷限定可见目录，平台以 HTTP 方式连接，便于多租户共享与集中运维。

### 4.3 安全边界（必须实现）

filesystem 工具直接触达文件，风险较高，需强制以下约束：

1. **目录白名单**：仅允许访问配置中的根目录，启动参数显式传入，禁止默认可访问用户主目录或仓库根目录。
2. **路径校验**：规范化路径并校验解析后的真实路径（含符号链接 `realpath`），阻止 `../` 路径穿越与符号链接逃逸。
3. **最小权限**：容器内以非 root 运行，文件系统只读挂载（除非明确需要写入）；写操作可单独开关，只读场景默认关闭。
4. **资源限制**：单文件大小、总文件数、搜索深度与超时上限，防止大文件耗尽上下文或磁盘。
5. **内容治理**：读取内容在进入模型上下文前做敏感信息检测与脱敏；防止文件内容中的间接 Prompt 注入。
6. **高风险确认**：`write_file`、`move_file`、`edit_file` 等写操作默认需人工确认或策略显式放行。
7. **租户隔离**：每个租户/每个运行实例使用独立目录与独立进程/容器，禁止跨租户挂载。
8. **全程审计**：记录调用者、工具名、规范化路径、结果与耗时（不记录完整文件内容）。

### 4.4 配置示例（示意）

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/data/tenant-a/workspace"
      ],
      "readOnly": true
    }
  }
}
```

平台侧工具调用（经策略层）示意：

```json
{
  "tool": "filesystem.read_file",
  "arguments": { "path": "/data/tenant-a/workspace/report.md" },
  "policy": { "require_approval": false, "timeout_ms": 5000, "audit": true }
}
```

### 4.5 与编排层的协同

- **Agent**：把 `filesystem-mcp` 作为工具，让用户以自然语言检索/整理指定目录中的文档。
- **RAG**：文档入库流水线可经由该工具读取受控目录中的文件，再做解析与切分。
- **Workflow**：作为文件处理节点，例如"读取目录 → 解析 → 生成摘要 → 写回结果"。

## 5. 实施与验收清单

- [ ] MCP Client 支持 stdio 与 Streamable HTTP，具备连接健康检查与重连。
- [ ] 工具注册表支持 `tools/list` 自动发现与 Schema 归一化。
- [ ] 平台 MCP Server 暴露至少 1 个受网关管控的 tools 端点并完成鉴权。
- [ ] `filesystem-mcp` 在目录白名单下运行，路径穿越、符号链接逃逸与越权写入测试全部通过。
- [ ] 所有工具调用纳入统一策略层：授权、超时、高风险确认、审计与 Trace。
- [ ] 工具结果中的敏感信息与间接 Prompt 注入有检测/处置机制。

## 6. 参考

- MCP 规范与 SDK：<https://modelcontextprotocol.io/>
- 官方参考服务器（含 filesystem）：<https://github.com/modelcontextprotocol/servers>
