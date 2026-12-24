# AI 网关设计

## 1. 定位

AI 网关是平台**所有模型流量的统一入口与治理面**。业务系统、编排层、控制台均通过网关访问模型，网关对上提供稳定的统一 API，对下屏蔽各厂商协议与计费差异。

> 原始描述中的"统一入口、路由降级、Token 计费、限流、安全、审计、缓存"方向正确；本节将每一项细化为可落地的机制，并补充了**模型注册表、上游凭证托管、流式计量、多租户成本归因**等必要能力。

## 2. 统一入口与协议适配

### 2.1 对外 API

- 主协议兼容 OpenAI `/v1/chat/completions`、`/v1/embeddings`、`/v1/completions`（含 `stream: true` 的 SSE 响应）。
- 逐步扩展兼容 Anthropic Messages 等厂商协议，由网关完成请求/响应双向转换。
- 统一错误格式与 `request-id`、`x-usage-*` 响应头，便于客户端排障与对账。

### 2.2 模型注册表与别名

业务侧只引用**模型别名**（如 `chat-standard`、`embed-default`），不直接写厂商模型名：

```text
alias → [provider, model, endpoint, 能力标签, 价格表, 优先级, 权重]
```

- **能力标签**：上下文长度、是否支持工具调用/结构化输出/视觉、最大输出 Token，用于路由前置校验。
- **切换无感**：模型升级或厂商迁移仅改注册表配置，业务代码不变。

### 2.3 Provider 适配器

每个厂商实现统一适配器接口：`Chat / Embed / Stream / TokenUsage / ErrorMap / HealthCheck`，负责鉴权注入、字段映射、错误码归一与用量解析。覆盖公有云厂商与本地推理服务（vLLM / Ollama / SGLang）。

## 3. 路由、故障转移与降级

### 3.1 路由决策维度

按优先级依次过滤与打分：

1. **能力匹配**：所需能力（工具调用、长上下文、多模态）不满足则剔除。
2. **权限与合规**：租户可用的 Provider/模型白名单、数据驻留要求。
3. **策略目标**：成本优先 / 延迟优先 / 质量优先 / 加权轮询 / 灰度比例。
4. **实时健康度**：错误率、P95 延迟、熔断状态、剩余配额。

### 3.2 故障转移与降级链

```text
主端点 (Provider A / model-x)
  ├─ 超时 / 5xx / 限流 → 重试（带退避，仅幂等请求）
  ├─ 熔断触发 → 切换到备用端点 (Provider B / model-y)
  └─ 全部不可用 → 降级到低成本模型 / 返回缓存 / 返回明确错误
```

- **熔断**：按端点统计滑动窗口错误率，达到阈值后熔断并半开探测，避免雪崩。
- **降级**：支持显式降级链配置与"预算耗尽自动降级"，降级时在响应中标记实际使用的模型，便于审计与用户告知。
- **一致性**：重试与故障转移必须保证**只按最终成功的一次调用计费**；带副作用的请求（如工具调用）不得盲目重试。

## 4. Token 计量与计费

### 4.1 计量口径

| 项目 | 说明 |
| --- | --- |
| 输入 Token | `prompt_tokens`，含系统提示、历史上下文与检索片段 |
| 输出 Token | `completion_tokens` |
| 缓存 Token | 命中平台缓存或 Provider 隐式缓存的 Token，按独立费率计价 |
| 推理/调用次数 | 用于按次计费或统计 |
| 实际用量优先 | 优先采用 Provider 返回的 `usage`；Provider 缺失时按 tokenizer 估算并标注估算来源 |

- **流式场景**：在流结束、客户端取消或异常中断时，均需结算已产生的用量并记账，避免漏计。
- **编排层归因**：一次业务请求可能触发多次模型调用，通过 `trace_id` 汇总到应用/租户维度。

### 4.2 成本与预算

- 价格表按 `provider + model + 时间区间` 维护，支持版本化与调价追溯。
- 成本 = 各 Token 类别用量 × 对应单价，支持多币种展示。
- **预算与配额**：租户/应用/API Key 三级日/月预算，超预算可配置为告警、限流或直接拒绝。

## 5. 限流与配额

| 维度 | 典型指标 | 用途 |
| --- | --- | --- |
| API Key / 租户 / 应用 | RPM、TPM、并发数 | 防止单租户挤占资源 |
| 模型 / Provider 端点 | 并发数、TPM | 保护上游配额与稳定 |
| 全局 | 总并发、总 TPM | 平台容量保护 |

- **算法**：令牌桶（允许短时突发）+ 滑动窗口（精确配额），分布式计数以保证多副本一致。
- **分层执行**：先租户配额，再模型/端点配额；先拒绝可以早失败的层级，减少无效开销。
- **响应**：返回 `429 Too Many Requests` 与 `Retry-After`，并记录限流事件用于容量规划。

## 6. 安全与合规

### 6.1 认证与授权

- 业务侧使用平台签发的 API Key 或 JWT/OIDC 身份；支持按应用、模型别名、工具权限做细粒度授权。
- 上游厂商 API Key **仅由网关加密托管**，绝不下发到客户端或编排层日志。

### 6.2 内容与数据安全

- **输入/输出安全**：Prompt 注入检测、敏感词与违规内容审核（可接外部审核服务），支持阻断或打标。
- **隐私脱敏**：对身份证号、手机号、邮箱、密钥等 PII/凭据做检测与脱敏，避免进入上游请求或日志。
- **数据边界**：可按租户/应用配置"禁止数据用于上游训练""仅允许境内端点"等策略，并在 Provider 适配层校验。
- **传输与存储**：全链路 TLS；敏感配置与日志加密存储，按保留期自动清理。

## 7. 审计与可观测性

### 7.1 审计记录

每次模型调用记录：`request_id`、`trace_id`、租户/应用/Key、模型别名与实际模型/端点、路由与降级原因、输入/输出摘要（脱敏）、Token 用量与成本、耗时与 TTFT、状态码、缓存命中标记、安全策略命中情况。

> 审计日志**默认不落盘完整 Prompt 与回答原文**；需要留存时按租户开关、加密存储并设置严格的访问控制与保留期。

### 7.2 指标与告警

- **RED**：请求量、错误率、延迟（含首 Token 延迟 TTFT、总时长）。
- **业务**：Token 消耗、成本、缓存命中率、降级/故障转移次数、限流拒绝数。
- **告警**：Provider 错误率突增、预算超阈值、P95 延迟劣化、缓存命中率异常下降。

## 8. 缓存

| 类型 | 键设计 | 适用 | 注意 |
| --- | --- | --- | --- |
| 精确缓存 | 规范化后的 `messages + model + 参数` 哈希 | 高频重复问答、批量任务 | 参数中温度、seed 等需纳入键；SSE 需支持流式回放 |
| 语义缓存 | 查询向量 + 相似度阈值 + 同知识域 | 语义相近的问答 | 存在答案不精确风险，需设置阈值、TTL 与人工反馈闭环 |

- **隔离**：缓存按租户/应用隔离，禁止跨租户命中，防止数据越权。
- **失效**：支持 TTL、按知识库/模型版本主动失效；含敏感或实时性要求的内容不缓存。
- **计量**：缓存命中的调用仍需记录审计与少量计量（命中次数、节省成本），但不重复向 Provider 计费。

## 9. 配置与调用示例

### 9.1 路由与策略配置（示意）

```yaml
model_aliases:
  chat-standard:
    endpoints:
      - provider: vendor-a
        model: vendor-a-chat-pro
        priority: 1
      - provider: vendor-b
        model: vendor-b-chat-large
        priority: 2
      - provider: local-vllm
        model: qwen-chat
        priority: 3        # 降级目标
    routing:
      strategy: cost_aware
      health_check: active+passive
      circuit_breaker:
        error_rate_threshold: 0.5
        window: 60s
        open_duration: 30s
    fallback: [vendor-b-chat-large, qwen-chat]
    capabilities: [tool_call, json_mode]
    price_table: prices/v1.yaml

policies:
  rate_limit:
    rpm: 600
    tpm: 300000
    concurrency: 50
  budget:
    daily_usd: 100
    on_exceed: reject
  cache:
    exact: { enabled: true, ttl: 3600s }
    semantic: { enabled: false }
  security:
    pii_masking: true
    prompt_guard: strict
```

### 9.2 调用示例

```bash
curl https://gateway.example.com/v1/chat/completions \
  -H "Authorization: Bearer $PLATFORM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "chat-standard",
    "messages": [{"role": "user", "content": "总结一下这份文档"}],
    "stream": true
  }'
```

## 10. 关键验收指标

- 所有模型调用 100% 经由网关，无绕行直连。
- 单端点故障时自动故障转移，业务侧无感知或收到明确降级标记。
- 流式/非流式/中断/失败场景的计量与账单一致，无漏计或重复计费。
- 缓存命中不跨租户；限流、预算、安全策略在网关统一生效。
