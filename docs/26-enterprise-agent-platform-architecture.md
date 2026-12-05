# 26 · 企业级 Agent 平台架构（推荐方案）

> 定位：这是「方案 C」的**最终落地架构基线**，不是选型报告，也不是产品说明书。
> 读者：企业架构师、平台负责人、后端/前端/SRE/安全/合规负责人。
>
> 关系：[25 企业蓝图](25-enterprise-blueprint.md) 回答「为什么」；本文回答「建成什么样、
> 怎么建、怎么验收」；[15 技术设计](15-option-c-technical-design.md) 与
> [16 实施方案](16-implementation-plan.md)、[27 渐进实施](27-lighthouse-to-platform-plan.md) 提供更细的模块与计划来源；
> [19 容器](19-s0-container.md)、[20 追踪](20-otel.md)、[21 鉴权](21-s2-auth-tenancy.md)、
> [22 CI](22-ci.md)、[23 S2 正式项](23-s2-full.md)、[24 产物](24-s3-artifacts.md) 是已落地的局部实现。
>
> 事实基线：2026-12-02 本机 `@deepseek-ai/dsh@0.2.2-rc.5`（MIT，Node ≥ 24.9）。
> DSH 仍在 rc 阶段，接口会变；本文所有「锁定版本 + 契约测试 + 季度升级」不是建议，而是前提。

---

## 0. 决策摘要（一页纸）

### 0.1 最终推荐

**方案 C：DSH 做执行内核，自研薄控制面，成熟组件补齐能力；先单租户 4 个月上线，再多租户 8 个月平台化。**

一句话：**用 DSH 换时间，用控制面换控制，用组件换覆盖面；先单点打穿，再平台化复制。**

三条「不做」：

1. **不把 DSH 当平台**：DSH 只负责「Agent 怎么跑」，不碰租户、审批、审计、计费、模型密钥。
2. **不把 Bisheng/Dify 当多租户底座**：Bisheng 做参考与单租户 fallback；Dify 的 License 限制多租户商业运营。
3. **不把 LangGraph/LangSmith 当核心**：LangGraph 只做 worker 内的图状子流程；LangSmith 只做 PoC 观测，生产用 Langfuse + OTel 双写。

### 0.2 架构形状：1 + 1 + N

```text
┌──────────────────────────────────────────────────────────────┐
│ 体验层：领域工作台 / 管理台 / 审批收件箱 / 审计台 / 嵌入 Chat   │
├──────────────────────────────────────────────────────────────┤
│ 控制面（自研，薄，多副本）                                     │
│ Gateway │ Orchestrator │ Session/Event │ Approval │           │
│ Tenant/Policy │ Worker Adapter                                 │
├──────────────────────────────────────────────────────────────┤
│ 能力层（可替换组件，N）                                       │
│ LiteLLM 模型网关 │ ContextForge MCP 网关 │ RAGFlow 知识 │      │
│ Langfuse 观测/评测 │ E2B/gVisor 沙箱 │ Temporal 长流程 │       │
├──────────────────────────────────────────────────────────────┤
│ 运行时（K8s，每 run 一个 Worker Pod）                          │
│ DSH（锁版本）+ 领域 Bundle + MCP Sidecar                       │
│ 只读根 · 非 root · 默认禁网 · 密钥不落 Pod                     │
├──────────────────────────────────────────────────────────────┤
│ 基础设施：Postgres / Redis / S3 / ClickHouse / OTel /          │
│ Keycloak 或 Entra ID / Vault 或 KMS / K8s                     │
└──────────────────────────────────────────────────────────────┘
```

### 0.3 五个关键数字

| 项 | 目标 | 验收方式 |
| --- | --- | --- |
| Phase 0 | 4 周，8–10 个 spike | 每个 spike 有通过/不通过标准 |
| Phase 1 单租户 MVP | 4 个月，20–50 名试点用户 | 任务成功率 ≥ 70%，无 P0 安全 |
| Phase 2 多租户 | 8 个月（累计 12 个月） | 跨租户越权 0，账单可对账 |
| 团队/投入 | 6–8 人，约 30 人月 | 按季度复盘 |
| 容量 | 单租户峰值 50 并发，平台 500 并发 | 压测 + 成本模型 |

### 0.4 只记三句话

1. **平台的价值在控制面，不在 runtime。** 控制面是护城河，runtime 是可替换件。
2. **每 run 一个容器，事件是事实源，审批在控制面。** 这三条决定可靠性与可审计性。
3. **先买单点价值，再谈平台化。** 没有领域 owner 和可验收任务，不要启动平台工程。

---

## 1. 目标、范围与非目标

### 1.1 业务目标

| # | 目标 | 可验收结果 |
| --- | --- | --- |
| G1 | 把领域专家从重复性材料工作中解放出来 | 单任务人工工时下降 ≥ 50% |
| G2 | 交付物可验收、可追溯 | 每个结论带引用，每个副作用可归因 |
| G3 | 关键动作可控 | 高风险动作 100% 经审批，审批留痕 |
| G4 | 成本可预算 | 单 run 成本可见、可限额、可归因 |
| G5 | 可复制 | 新领域接入 ≤ 6 周（工具 + 知识 + 评测） |

### 1.2 范围

**做：**

- 垂直领域 Agent 工作台：用户带「案件/项目/工单」进来，Agent 在工作区完成文档、表格、检查项、报告；
- 多租户 SaaS + 私有化部署，同一套镜像、配置差异；
- 单租户峰值 50 并发 run，平台 500 并发；
- 模型以 DeepSeek 为主，允许租户配置其他 OpenAI 兼容模型；
- 关键动作人工审批，全过程审计。

**不做（至少第一年不做）：**

- 通用 IDE 编码 Agent；
- 公开的 Agent 市场 / 插件交易；
- 模型训练与微调；
- 无审批的全自动对外执行；
- 自研基础模型、向量数据库、K8s、身份系统、密钥系统。

### 1.3 假设（任何一条不成立都要回来改设计）

| # | 假设 |
| --- | --- |
| A1 | 用户以「工作区/案件」为单位协作，一个案件可有多轮任务与多个交付物 |
| A2 | 交付物是文件（docx/xlsx/pptx/pdf）与结构化结论，不是代码 PR |
| A3 | 存在领域知识库（法规、SOP、历史案例），回答必须带引用 |
| A4 | 关键动作（对外提交、删除、批量修改）需要人工审批并留痕 |
| A5 | 形态是 SaaS 多租户，同时支持私有化部署 |
| A6 | 团队 6–8 人，具备 TypeScript / K8s / Postgres 能力 |
| A7 | 安全与合规可接受「容器 + 策略沙箱」作为执行边界 |
| A8 | 业务方能提供 20–30 条可判分的评测任务与领域 SME |

### 1.4 干系人与 RACI

| 角色 | 职责 | RACI |
| --- | --- | --- |
| 企业架构师 | 架构基线、ADR、跨团队取舍 | A |
| 平台负责人 | 交付、团队、预算、SLO | A/R |
| 领域负责人 | 场景、SOP、评测集、验收 | A |
| 安全/合规 | 威胁模型、渗透、审计、数据驻留 | C/A（安全事项） |
| SRE | 部署、容量、On-call、DR | R |
| 前端 | 工作台、审批、审计台 | R |
| 后端 | 控制面、适配器、领域工具 | R |
| 采购/法务 | License、合同、数据条款 | C |

> RACI 只写 A/R/C，不写 I；每个交付物必须只有一个 A。

---

## 2. 架构原则与质量属性

### 2.1 五条原则

1. **平台 = 控制面，不是 runtime。** 控制面拥有身份、租户、会话、审批、审计、计费；runtime 只执行。
2. **执行内核可替换。** DSH 通过薄 adapter 接入；adapter 是唯一允许 import DSH 的代码。
3. **每 run 隔离。** 一个 run 一个容器/进程；DSH 的 sandbox policy 是纵深防御，不是安全边界。
4. **事件是事实源。** 状态是投影，恢复靠重放，审计靠同一条流；DSH session 只是执行态。
5. **先买后建。** 只自研控制面与领域差异化；IdP、KMS、K8s、DB、搜索、模型网关、队列、可观测后端、计费引擎全部买/复用。

### 2.2 六条可验收承诺

| 维度 | 承诺 | 目标指标（第一年） |
| --- | --- | --- |
| 可靠性 | 进程崩溃不丢状态，重试不重复副作用 | 恢复成功率 ≥ 99%，重复副作用 = 0 |
| 安全 | 每个副作用可归因到「谁、什么权限、谁批准」 | 审计覆盖率 100%，越权事件 0 |
| 性能 | 并发可控、时延可预测、有背压 | 提交 p95 < 300ms，事件落库 p95 < 1s |
| 成本 | 单任务可预算、可归因、可优化 | 超预算率 < 1%，成本可分摊到租户 |
| 可运维 | 可灰度、可回滚、可观测、可告警 | 回滚 < 5min，MTTR < 30min |
| 可扩展 | 工具/模型/入口可插拔且版本化 | 新工具接入 ≤ 3 天，破坏性变更 0 |

### 2.3 三条不变量

1. **每个副作用可归因**：租户、用户、会话、工具、参数、审批人、结果，一个都不能少。
2. **每次执行可取消、可超时、可重试**：重试必须幂等，否则明确标记「不可重试」。
3. **每次变更可回滚**：模型、提示、工具 schema、Skill、策略全部版本化，可灰度、可回退。

### 2.4 十条边界规则

1. DSH 不进控制面；控制面不 import DSH 包。
2. 每 run 一个进程/容器；不共享 DSH 进程。
3. 事件是事实源；不允许只靠日志推断状态。
4. 审批在控制面；DSH 的 approval 只作为「请求」，不是「决定」。
5. 模型密钥只在网关；worker 不直连模型厂商。
6. 领域能力 MCP-first；深度集成才写 DSH tool 包。
7. 只有 adapter 接触 DSH；升级只改 adapter 与契约测试。
8. 幂等 + fencing；旧 worker 不能写新状态。
9. 默认拒绝网络；worker 只放行模型网关、MCP 网关、产物存储。
10. 先买后建；不重复造基础设施。

---

## 3. 总体架构

### 3.1 分层职责

| 层 | 职责 | 不做什么 |
| --- | --- | --- |
| 体验层 | 工作台、管理台、审批收件箱、审计台、嵌入 Chat | 不直接调用 DSH，不持有模型密钥 |
| 控制面 | 身份、租户、调度、会话、事件、审批、配额、计费、审计 | 不执行工具，不跑 Agent 循环 |
| 能力层 | 模型网关、MCP 网关、知识、观测、评测、沙箱、长流程 | 不拥有租户生命周期 |
| 运行时 | 每 run 的 DSH 执行、工具调用、文件读写、事件上报 | 不做多租户、不做审批决定、不持久化业务状态 |
| 数据层 | Postgres、Redis、对象存储、ClickHouse、OTel | 不承载业务逻辑 |

### 3.2 C4 上下文

**参与者：** 领域用户、审批人、租户管理员、平台管理员、审计员、领域 SME。

**外部系统：** 企业 IdP（OIDC/SAML/SCIM）、模型供应商、业务系统（案件/工单/文档）、对象存储、密钥管理、通知（邮件/IM）、SIEM。

**边界：** 平台不直接改写业务系统；所有写操作经工具 + 审批 + 幂等键，必要时由业务系统提供补偿接口。

### 3.3 控制面组件视图

```text
                    ┌─────────────────────────────┐
                    │  Gateway（REST + SSE）       │
                    │  OIDC / 租户 / 限流 / 幂等   │
                    └──────────────┬──────────────┘
                                   │
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
     ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
     │ Orchestrator   │   │ Session/Event  │   │ Approval       │
     │ 队列/状态机/租约│   │ 追加事件/投影  │   │ 工单/双人/SLA  │
     │ 重试/取消/配额  │   │ SSE/回放/归档  │   │ 失败关闭       │
     └───────┬────────┘   └───────┬────────┘   └───────┬────────┘
             │                    │                    │
             ▼                    ▼                    ▼
     ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
     │ Tenant/Policy  │   │ Worker Adapter │   │ Model Gateway  │
     │ 租户/RBAC/配额 │   │ DSH 协议翻译   │   │ 路由/预算/密钥 │
     └────────────────┘   └───────┬────────┘   └────────────────┘
                                  │ JSON-RPC/stdio
                                  ▼
                        ┌──────────────────┐
                        │ DSH Worker Pod   │
                        │ DSH + Bundle+MCP │
                        └──────────────────┘
```

### 3.4 一次 run 的数据流

1. 用户提交任务 → Gateway 认证、解析租户、幂等检查 → Orchestrator 创建 `run` 与 `run.created` 事件。
2. Orchestrator 入队 → 调度器租约一个 worker → 状态 `queued → running`。
3. Worker 启动 DSH → adapter 把 DSH 事件规范化为控制面事件 → 批量上报 Session/Event。
4. 工具调用：本地工具 / MCP 工具 / 产物写入；写操作携带幂等键。
5. 需要审批：worker 发 `approval/requested` → 控制面建工单 → worker checkpoint 并退出（park）→ 状态 `waiting_approval`。
6. 审批人决定 → 批准则重新入队，恢复 session 与工作区；拒绝则 `cancelled`。
7. 结束：产物上传、成本入账、`run.completed/failed/cancelled` → 审计导出。

### 3.5 正常路径时序

```text
用户        Gateway      Orchestrator    Worker(DSH)     Event Store     Approval
 │──提交────▶│──建 run──▶│──租约/调度────▶│                │               │
 │           │            │                │──turn/tool────▶│               │
 │           │            │                │──tool/result──▶│               │
 │           │            │                │──approval/req─▶│──────────────▶│
 │           │            │                │◀──park/exit────│               │
 │           │            │◀──waiting_approval─────────────│               │
 │           │            │◀──批准─────────────────────────────────────────│
 │           │            │──resume───────▶│                │               │
 │           │            │                │──run.completed▶│               │
 │◀──SSE─────│◀──事件投影─│                │                │               │
```

### 3.6 崩溃恢复路径

```text
Worker 崩溃 / 节点故障
  → 心跳停止
  → 租约 30s 过期
  → Orchestrator CAS 递增 fencing_token，状态 running → queued
  → 旧 worker 的任何写入因 fencing_token 不匹配被拒绝
  → 新 worker 恢复：DSH session 快照 + 工作区快照 + 事件重放
  → 从最后一个安全点继续，已完成的工具调用按幂等键去重
```

---

## 4. 控制面设计

### 4.1 模块清单

| 模块 | 职责 | 关键接口 | 数据 | 失败模式 |
| --- | --- | --- | --- | --- |
| Gateway | 认证、租户解析、限流、幂等、SSE 转发 | `POST /v1/runs`、`GET /v1/runs/{id}/events` | 无状态 | 限流误伤、SSE 断连 |
| Orchestrator | 队列、状态机、租约、重试、取消、配额、公平调度 | 内部 RPC / 队列 | `runs`、`run_queue` | 队列积压、重复调度 |
| Session/Event | 追加事件、投影、SSE、回放、归档、审计导出 | `POST /internal/runs/{id}/events:batch` | `run_events`、`run_projections` | 事件丢失、投影滞后 |
| Approval | 工单、双人审批、SLA 升级、失败关闭 | `POST /v1/approvals/{id}/decision` | `approvals`、`approval_steps` | 审批卡住、越权批准 |
| Tenant/Policy | 租户、RBAC/ABAC、配额、数据驻留、删除 | 内部 API | `tenants`、`memberships`、`quotas` | 配额泄漏、越权 |
| Worker Adapter | DSH 协议翻译、事件规范化、工具名映射、审批桥 | JSON-RPC/stdio | 无状态 | 协议不兼容、映射错误 |
| Model Gateway | 路由、降级、预算、缓存、密钥 | OpenAI 兼容 API | `usage_ledger` | 供应商故障、成本失控 |
| Knowledge | 摄取、检索、引用 | MCP / REST | 向量索引、文档元数据 | 检索质量、越权 |
| Artifact | 产物版本、预签名下载、保留 | S3 API | `artifacts` | 丢失、越权下载 |
| Eval/Cost | 评测集、指标、成本账本 | 内部 API | `eval_runs`、`usage_ledger` | 评测漂移 |

> 前 6 个是「必自研」；后 4 个可先买/复用，但接口要归平台所有。

### 4.2 Run 状态机

```text
queued ──lease──▶ running ──completed──▶ succeeded
  ▲                  │
  │ approved         ├──approval/request──▶ waiting_approval
  └──────────────────┘                         │
                                               │ rejected / timeout
                                               ▼
                                            cancelled
  running ──unrecoverable / retry exhausted──▶ failed
  queued / running / waiting_approval ──cancel──▶ cancelled
```

> 说明：`waiting_approval → queued` 是批准后的恢复路径；拒绝或超时进入 `cancelled`。
> `failed` 只从 `running` 进入；终态不可逆。

| 转移 | 触发 | 守卫 | 副作用 |
| --- | --- | --- | --- |
| queued → running | 调度器租约 | 配额足够、worker 可用 | 写 `run.started`，发 fencing_token |
| running → waiting_approval | approval/requested | 审批策略命中 | 保存 checkpoint、释放 worker |
| waiting_approval → queued | 批准 | 审批有效、未过期 | 写 `approval.decided`，重新入队 |
| running → succeeded | run.completed | 产物已上传、成本已入账 | 写 `run.completed` |
| running → failed | 不可恢复错误 | 重试耗尽 | 写 `run.failed`，保留现场 |
| queued/running/waiting → cancelled | 用户/管理员取消 | 权限校验 | 写 `run.cancelled`，清理资源 |

**不变量：**

- 终态不可逆；
- 同一 run 同时最多一个有效 fencing_token；
- `waiting_approval` 不占 worker；
- 所有转移写事件，事件带 `seq` 与 `producer_epoch`。

### 4.3 队列、租约与公平调度

- **队列**：MVP 用 Postgres `FOR UPDATE SKIP LOCKED`；规模上来再换 Kafka/SQS，接口不变。
- **租约**：worker 每 5s 心跳；30s 未心跳视为过期；过期后 CAS 递增 `fencing_token`。
- **重试**：只读工具可重试；写工具默认不重试，除非工具声明支持幂等键；最多 2 次，指数退避。
- **取消**：API 置 `cancelling` → 通知 worker → `SIGTERM` → 10s 后 `SIGKILL` → 清理 → `cancelled`。
- **公平调度**：按租户权重 + 并发上限；高优租户单独队列；避免噪声邻居。
- **配额**：租户级并发 run、每日 token、每日工具调用、存储；超限 429 或排队，按套餐区分。

### 4.4 Gateway

- 认证：OIDC Authorization Code + PKCE；服务间 mTLS + 短期 token。
- 租户：从 token claim `tenant_id` 取，**不信任请求体**。
- 限流：租户 + 用户双层令牌桶；run 提交额外受并发配额约束。
- 幂等：`Idempotency-Key` 头 → 24h 内同 key 返回同一 run。
- SSE：断线重连带 `Last-Event-ID`；事件按 `seq` 补发；心跳 15s。

### 4.5 Session/Event

**事件信封：**

```json
{
  "event_id": "01J...",
  "tenant_id": "t_123",
  "run_id": "r_456",
  "seq": 42,
  "producer_epoch": 3,
  "schema_version": 1,
  "type": "tool/result",
  "ts": "2026-12-02T21:00:00.123Z",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "idempotency_key": "r_456:17",
  "payload": {
    "tool": "mcp__banking-a__kb_search_ab12cd34",
    "status": "ok",
    "duration_ms": 812,
    "result_digest": "sha256:..."
  }
}
```

**事件类型：**

| 类型 | 何时 | 关键字段 |
| --- | --- | --- |
| `run.created` | 提交 | tenant、user、workspace、input_digest |
| `run.queued` | 入队 | priority、quota_snapshot |
| `run.started` | 租约 | worker_id、fencing_token、image_digest |
| `turn.started` | 每轮 | turn_index |
| `tool/call` | 工具调用前 | tool、args_digest、approval_required |
| `tool/result` | 工具返回 | status、duration、result_digest |
| `approval/requested` | 需审批 | approval_id、risk、deadline |
| `approval/decided` | 审批决定 | decision、approver、reason |
| `artifact/written` | 产物写入 | artifact_id、version、sha256 |
| `run.completed` | 成功 | output_digest、usage |
| `run.failed` | 失败 | error_code、retryable、stack_digest |
| `run.cancelled` | 取消 | actor、reason |
| `usage/recorded` | 计量 | model、tokens、cost_micros |

**存储：**

- `run_events` 只追加；唯一键 `(run_id, seq)`；按月分区；热存 90 天，归档 7 年（按合规）。
- 投影表 `run_projections` 可在任意时刻从事件重建；重建工具必须可重复执行。
- 事件写入与 outbox 同事务；下游（审计、计费、通知）从 outbox 消费，避免双写不一致。

### 4.6 Approval

- **策略**：按工具、风险等级、租户配置决定「免审批 / 单人 / 双人 / 指定角色」。
- **双人审批**：发起人与审批人不能同一人；高风险动作要求不同角色。
- **SLA**：默认 4 小时；超时升级到上级；再超时失败关闭（不自动放行）。
- **park/resume**：审批期间 worker 退出，不占 Pod；批准后从 checkpoint 恢复。
- **审计**：审批人、时间、理由、看到的上下文摘要、决定，全部入事件与审计库。
- **失败关闭**：审批服务不可用时，高风险动作默认拒绝，不允许「先执行后补批」。

### 4.7 Tenant/Policy

- **租户模型**：`tenant → workspace → user`；租户是计费、配额、数据隔离的单位。
- **角色**：owner、admin、operator、approver、auditor、viewer；领域可扩展 ABAC。
- **配额**：并发 run、token/天、工具调用/天、存储 GB、 artifact 版本数。
- **数据驻留**：租户绑定 region；控制面元数据与数据面同 region；跨区只同步必要元数据。
- **删除**：租户删除走异步任务，覆盖 DB、对象存储、索引、备份；保留审计最小集。
- **RLS**：所有业务表带 `tenant_id`，应用层强制过滤 + Postgres RLS 兜底。

### 4.8 Worker Adapter（唯一 DSH 耦合点）

| DSH 侧 | 控制面侧 | 说明 |
| --- | --- | --- |
| `initialize` | worker 注册 | 必须带 `cwd`；握手返回 DSH 版本 |
| `session/query` | 创建执行会话 | 每 run 唯一 session id |
| `session/prompt` | 提交任务 | 流式事件转 `turn.*` |
| `session.event` | `tool/call`、`tool/result`、`assistant/message` | 事件规范化 |
| `approval/request` | `approval/requested` | 阻塞当前 turn；adapter 负责 park |
| `session/status` | 心跳/状态 | 映射到租约 |
| `shutdown` | 正常结束 | 先 drain 再退出 |
| 无 cancel RPC | `run.cancel` | 关闭/杀进程组，10s 强杀 |
| 工具名 `mcp__<server>__<tool>_<hash>` | 工具注册表 | 前缀匹配 + 哈希白名单，禁止直接透传 |

**适配器规则：**

- 只做协议翻译，不做业务判断；
- 所有 DSH 事件先落本地 buffer，再批量上报；上报失败重试，不阻塞 turn；
- 版本不兼容时拒绝启动，返回明确错误码；
- adapter 的契约测试覆盖：初始化、流式、工具调用、审批、取消、崩溃、升级。

---

## 5. 运行时设计

### 5.1 Worker Pod 组成

```text
┌──────────────────────── Worker Pod ────────────────────────┐
│  adapter（Node/Go）：HTTP/JSON ↔ DSH JSON-RPC/stdio        │
│  DSH（锁版本）：--profile sdk-minimal + 领域 bundle         │
│  领域 bundle：preset / skills / tools / permission presets │
│  MCP sidecar：知识、案件、产物、业务系统（按需）            │
│  工作区卷（rw，限额）：/workspace                           │
│  只读根 / 非 root 10001 / drop ALL / seccomp RuntimeDefault │
│  网络：默认拒绝；仅放行模型网关、MCP 网关、产物存储         │
└────────────────────────────────────────────────────────────┘
```

### 5.2 容器安全基线

| 控制 | 值 | 说明 |
| --- | --- | --- |
| 用户 | `10001:10001` | 非 root |
| 根文件系统 | 只读 | 需要写的地方用 emptyDir/PVC |
| capabilities | drop ALL | 不保留任何 capability |
| seccomp | RuntimeDefault | 高阶场景用 gVisor/Kata |
| pids | 256 | 防 fork 炸弹 |
| 内存/CPU | request 1.5Gi/1，limit 2Gi/2 | 按压测校准 |
| service account token | 不挂载 | 防止调用 K8s API |
| 网络 | default-deny + 白名单 | 禁止 IMDS `169.254.169.254` |
| 临时存储 | 限额 + 清理 | 防磁盘打满 |
| 镜像 | 固定 digest + 签名 | 禁止 latest |

> DSH 的 sandbox policy 负责「路径/命令」级约束，是**纵深防御**；真正的边界是容器 +
> 网络策略 +（高合规）gVisor/Kata。两者都要有，不能互相替代。

### 5.3 DSH 调用与事件映射

- 模式：`dsh --profile sdk-minimal`，adapter 通过 stdio 发 JSON-RPC；不使用 Web UI。
- 初始化：`initialize` 必须带 `cwd=/workspace`；返回版本、能力、工具清单。
- 会话：每 run 唯一 `session_id`；同一 `DSH_HOME` 下不能复用；`DSH_HOME` 指向可写临时卷。
- 事件：`session.event` 是主事件流；`session.status` 用于心跳；`session.query.completed` 用于收尾。
- 工具名：MCP 工具名会被规范化（如 `mcp__banking-a__kb_search_ab12cd34`），权限与审计用前缀 + 哈希白名单。
- 审批：`approval/request` 只作为「请求」；adapter 转控制面，收到决定后回 `allowed-once`/`rejected`。
- 取消：无 cancel RPC；adapter 关闭 stdin、发 `SIGTERM`、10s 后 `SIGKILL`，清理进程组。
- 崩溃：adapter 退出即 run 失败；控制面按租约过期重调度。

### 5.4 检查点与恢复

- **执行态**：DSH session JSONL + 工作区文件。park 时上传到对象存储，路径 `runs/{run_id}/epoch/{n}/`。
- **业务态**：控制面事件。恢复时先重放事件得到 run 状态，再恢复 DSH session 与工作区。
- **幂等**：工具结果按 `(run_id, tool_call_index)` 去重；外部副作用要求工具支持幂等键或补偿。
- **fencing**：worker 每次写状态必须带 `fencing_token`；DB 条件更新失败即拒绝。
- **不依赖 tmpfs**：checkpoint 不能只放 tmpfs；tmpfs 只做临时缓存。

### 5.5 冷启动与预热

- 镜像约 1.9GB；冷启动 7–8s；目标 p95 < 8s，预热池命中 < 2s。
- 预热池：保持 10% 空闲 worker；镜像预拉取；DSH 二进制与 bundle 预置。
- 预热 worker 不绑定租户；分配时注入租户 token 与工作区。
- 大批量任务用队列削峰；不为峰值常备 100% 容量。

### 5.6 容量模型

| 口径 | 50 并发（单租户） | 500 并发（平台） |
| --- | --- | --- |
| Worker request | 1 vCPU / 1.5Gi | 500 vCPU / 750Gi |
| Worker limit | 2 vCPU / 2Gi | 1000 vCPU / 1Ti |
| 控制面 | 8 vCPU / 16Gi | 32 vCPU / 64Gi |
| Postgres | 4 vCPU / 16Gi | 16 vCPU / 64Gi |
| Redis | 2 vCPU / 4Gi | 8 vCPU / 16Gi |
| 对象存储 | 按产物量 | 按产物量 + 归档 |
| 说明 | 按 1.4 vCPU 平均占用估算约 70 vCPU | 约 700 vCPU；若严格按 2 vCPU request 预留则 1000 vCPU，以压测为准 |

> 容量不是拍脑袋：用 Little's Law 算平均并发，用压测校准单 worker 的 CPU/内存/启动时间，
> 再乘安全系数。500 并发 × 10 分钟 = 72k run/天是峰值吞吐，不是日均；日均 10k 对应平均
> 约 69 并发，容量按峰值 + 队列设计。

---

## 6. 能力层选型

### 6.1 选型结论

| 能力 | 决策 | 选型 | License | 理由 | 退出方式 |
| --- | --- | --- | --- | --- | --- |
| 执行内核 | 用 | DSH `0.2.2-rc.5` | MIT | 机制完整，省 12–18 人月 | adapter 隔离，可换 headless/SDK |
| 控制面 | 自研 | 6 模块 | 自有 | 平台护城河 | 不适用 |
| 模型网关 | 买/复用 | LiteLLM | MIT 核心 + EE | 密钥、路由、预算、fallback | OpenAI 兼容接口，可替换 |
| MCP 网关 | 复用 | ContextForge | Apache-2.0 | 工具注册、发现、治理 | MCP 标准，可替换 |
| 观测/评测 | 复用 | Langfuse | MIT 核心 + EE | 可自托管、可导出 | OTel + 导出，可换 |
| 沙箱 | 复用 | E2B 或 gVisor/Kata | Apache-2.0 / 开源 | 容器边界，防逃逸 | 标准容器接口 |
| 知识/RAG | 复用 | RAGFlow | Apache-2.0 | 文档解析/上下文引擎 | 检索 API 抽象 |
| 长流程 | 可选 | Temporal | MIT | 审批 park、超时、补偿 | 工作流接口抽象 |
| 图编排 | 可选 | LangGraph | MIT | 确定性/图状子流程 | 仅 worker 内，可移除 |
| 身份 | 买 | Keycloak / Entra ID | 开源/商业 | SSO/OIDC/SCIM | 标准协议 |
| 密钥 | 买 | Vault / 云 KMS | 开源/商业 | 密钥不落盘 | 标准 API |
| 数据 | 买 | Postgres/Redis/S3/ClickHouse | 开源/商业 | 不重复造 | 标准接口 |

### 6.2 为什么不是它们

| 候选 | 结论 | 原因 |
| --- | --- | --- |
| Bisheng | 参考 + 单租户 fallback | 最接近企业级（租户树/OpenFGA/SSO/审计），但作为多租户底座深度定制与升级耦合高；企业版边界需核验 |
| Dify | 不做多租户底座 | 产品完整，但 License 限制多租户商业运营；单租户内部可用 |
| Coze Studio | 不选 | Apache-2.0 干净，但 SSO/审计/细粒度 RBAC 薄，治理不足 |
| LangGraph | 可选编排库 | 图/检查点/HITL 强；但不是平台，无多租户/审批/审计/沙箱 |
| LangSmith | 仅 PoC | 观测/评测体验好，但闭源、自托管仅 Enterprise、锁定风险 |
| LangGraph Platform | 不选 | 商业部署 runtime，不是控制面；自托管需 Enterprise license |
| n8n | 仅内部 | Sustainable Use License，不适合作为对外平台 |
| Phoenix | 仅内部 | Elastic License 2.0，不得对外托管 |

### 6.3 组件接入规则

- 所有组件只通过平台定义的接口接入；不允许业务代码直接依赖组件 SDK。
- 模型网关暴露 OpenAI 兼容 API；MCP 网关暴露 MCP；观测用 OTLP；存储用 S3/Postgres 标准协议。
- 每个组件必须有：健康检查、超时、重试、熔断、指标、降级方案、License 记录。
- 组件升级走与控制面相同的灰度/回滚流程。

---

## 7. 数据与事件设计

### 7.1 核心表

| 表 | 关键列 | 说明 |
| --- | --- | --- |
| `tenants` | id、name、region、plan、status | 计费/隔离单位 |
| `users` | id、email、idp_subject | 全局用户 |
| `memberships` | tenant_id、user_id、role | 租户成员与角色 |
| `workspaces` | id、tenant_id、name、owner | 案件/项目 |
| `runs` | id、tenant_id、workspace_id、status、fencing_token、attempt、created_at | run 主表 |
| `run_events` | run_id、seq、type、payload、schema_version、created_at | 只追加，按月分区 |
| `approvals` | id、run_id、status、risk、deadline、policy | 审批工单 |
| `approval_steps` | approval_id、step、approver_id、decision、reason | 单人/双人步骤 |
| `artifacts` | id、run_id、version、sha256、storage_key | 产物版本 |
| `usage_ledger` | tenant_id、run_id、model、tokens、cost_micros | 成本账本 |
| `audit_log` | id、tenant_id、actor、action、resource、hash_prev、hash_curr | 审计链 |
| `outbox` | id、aggregate_id、type、payload、published_at | 事务外发 |

### 7.2 幂等与 fencing

- **幂等键**：`run_id + tool_call_index`；工具可再加业务键（如 `case_id + action`）。
- **工具契约**：写工具必须声明 `idempotent: true/false`；false 的工具不允许自动重试。
- **fencing**：`runs.fencing_token` 单调递增；worker 写事件/结果时带 token；DB 条件更新失败即拒绝。
- **外部副作用**：无法幂等的写操作走 saga：预留 → 执行 → 确认/补偿；每一步入事件。
- **去重**：`run_events` 唯一键 `(run_id, seq)`；工具结果表唯一键 `(run_id, tool_call_index)`。

### 7.3 审计

- 审计链按 `tenant_id + day` 计算 `hash_prev/hash_curr`；每日锚定到对象存储 WORM 桶。
- 审计日志独立账号/桶，平台管理员只读；写入用 append-only 角色。
- 审计内容：谁、何时、哪个租户、哪个 run、哪个工具、参数摘要、审批人、结果摘要、IP/UA。
- 导出：按租户/时间范围导出 JSONL/CSV；导出动作本身也审计。
- 保留：默认 7 年；可按合规配置；删除租户时保留最小审计集。

### 7.4 数据分类与加密

| 级别 | 示例 | 控制 |
| --- | --- | --- |
| Public | 公开法规 | 普通 |
| Internal | 平台配置 | 租户隔离 + 加密 |
| Confidential | 案件材料、合同 | 租户级 KMS 密钥 + 字段加密 + 审计 |
| Restricted | 密钥、个人敏感信息 | 不落 worker、不落日志、DLP |

- 传输 TLS 1.2+；存储 AES-256；密钥轮换 ≥ 90 天。
- 日志脱敏：不记录 prompt 全文、工具参数原文、token、密钥；只记摘要/哈希。
- 数据驻留：租户绑定 region；备份不跨区，除非合同允许。

### 7.5 备份与 DR

| 项 | 目标 |
| --- | --- |
| Postgres | PITR 7 天，RPO ≤ 5 分钟，RTO ≤ 1 小时 |
| 对象存储 | 版本化 + 跨区复制（可选），RPO ≤ 15 分钟 |
| Redis | 不作为事实源；丢失可重建 |
| 事件 | 热存 90 天 + 归档 7 年；归档可恢复 |
| 演练 | 每季度一次 restore game day；每半年一次区域故障演练 |

---

## 8. 多租户与安全

### 8.1 租户隔离矩阵

| 维度 | 隔离方式 | 验证 |
| --- | --- | --- |
| 身份 | IdP 租户 claim + 平台 membership | 跨租户 token 拒绝 |
| 数据 | `tenant_id` + RLS + 租户级 KMS | 跨租户查询测试 |
| 计算 | 每 run 独立 Pod；节点池隔离（高优租户） | 逃逸/噪声邻居测试 |
| 网络 | NetworkPolicy 默认拒绝；按租户 egress 白名单 | 连通性矩阵测试 |
| 模型 | 租户配额 + 预算 + 路由策略 | 超额 429、账单核对 |
| 工具 | 租户工具白名单 + MCP 网关策略 | 未授权工具拒绝 |
| 审计 | 租户维度审计链 + 导出隔离 | 审计员跨租户不可见 |
| 删除 | 异步删除任务 + 备份覆盖 | 删除后不可恢复验证 |

### 8.2 身份与权限

- SSO：OIDC 为主，SAML 按客户；SCIM 同步用户/组。
- MFA：管理员与审批人强制。
- RBAC：平台角色 + 租户角色 + 领域角色；高风险动作要求 ABAC（风险等级、金额、数据级别）。
- 服务身份：SPIFFE/短 token；禁止长期静态密钥。
- 权限变更审计：谁授予、谁撤销、何时生效。

### 8.3 审批治理

- 高风险动作清单：对外提交、删除、批量修改、资金/合同相关、跨租户数据访问。
- 双人审批：发起人与审批人分离；必要时要求法务/合规角色。
- SLA：4 小时；超时升级；再超时失败关闭。
- 审批可见性：审批人看到任务摘要、工具参数、风险提示、历史类似决定；不看到无关敏感数据。
- 代理审批：仅限授权代理人，代理关系审计。

### 8.4 威胁模型（STRIDE 摘要）

| 威胁 | 向量 | 控制 | 验证 |
| --- | --- | --- | --- |
| 提示注入 | 文档/网页/工具返回夹带指令 | 指令层级、工具白名单、输出校验、高风险审批、沙箱 | 注入样本集、红队 |
| 工具投毒 | 恶意 MCP server / 工具描述 | bundle 签名、工具注册审核、schema 校验、egress 白名单 | 供应链扫描、契约测试 |
| SSRF/IMDS | 工具访问内网/元数据 | 默认拒绝网络、IMDS 黑洞、egress 代理 | 网络策略测试 |
| 沙箱逃逸 | 容器/内核漏洞 | 非 root、只读根、drop ALL、seccomp、gVisor/Kata | 逃逸演练、CVE 扫描 |
| 密钥泄漏 | 日志/环境变量/产物 | 密钥不落 worker、短期 token、DLP、日志脱敏 | 密钥扫描、审计 |
| 跨租户越权 | IDOR/缓存/索引 | token claim、RLS、租户级密钥、隔离测试 | 越权测试、代码审计 |
| 审计篡改 | 内部人/入侵 | 哈希链、WORM、独立账号、外部锚定 | 篡改检测演练 |
| 模型供应链 | 供应商/代理 | 供应商白名单、网关、输出过滤、版本锁定 | 供应商评估、回归 |
| 拒绝钱包 | 恶意刷量 | 配额、预算、限流、异常检测 | 压测、账单核对 |

### 8.5 安全测试与合规

- SAST/DAST/依赖扫描/镜像扫描/SBOM/签名/许可证扫描进 CI。
- 上线前：威胁建模、渗透测试、红队（注入/越权/逃逸）、密钥扫描。
- 合规映射：SOC 2 / ISO 27001 / 等保 2.0（按客户市场），保留证据链。
- 漏洞响应：CVSS ≥ 7 的 72 小时内修复；DSH/依赖升级走紧急通道。
- 供应链：镜像 digest 固定、cosign 签名、SBOM 存档、构建可复现。

---

## 9. 部署架构

### 9.1 环境

| 环境 | 用途 | 数据 | 升级 |
| --- | --- | --- | --- |
| dev | 开发自测 | 合成数据 | 随时 |
| staging | 集成/压测/预发 | 脱敏数据 | 与 prod 同版本 |
| prod | 生产 | 真实数据 | 灰度 |
| private | 客户私有化 | 客户数据 | 客户窗口 |

### 9.2 K8s 拓扑

```text
┌────────────────────── K8s Cluster ──────────────────────┐
│ ns: platform-system                                      │
│   ingress / cert-manager / external-secrets / otel       │
│                                                          │
│ ns: platform-control                                     │
│   gateway (3) · orchestrator (3) · session-event (3)     │
│   approval (2) · tenant-policy (2) · adapter (2)         │
│   HPA by CPU/RPS/queue depth                             │
│                                                          │
│ ns: platform-runtime                                     │
│   run-controller (operator) · warm-pool (10%)            │
│   worker Pods (每 run 一个，restartPolicy: Never)        │
│   node pool: worker（taint，禁止控制面调度）              │
│                                                          │
│ ns: platform-observability                               │
│   otel-collector · langfuse · dashboards                 │
└──────────────────────────────────────────────────────────┘
外部：Postgres（HA）· Redis（HA）· 对象存储 · ClickHouse · Vault/KMS · IdP
```

### 9.3 部署单元

| 单元 | 副本 | 说明 |
| --- | --- | --- |
| gateway | 3 | 无状态；HPA |
| orchestrator | 3 | 无状态；队列在 Postgres |
| session-event | 3 | 无状态；写入 Postgres，SSE 用 Redis Streams |
| approval | 2 | 无状态；工单在 Postgres |
| tenant-policy | 2 | 缓存租户/配额 |
| adapter | 2 | 每 worker 一个 sidecar 更常见；独立部署用于共享协议转换 |
| run-controller | 2 | 监听队列，创建/回收 worker |
| warm-pool | 10% | 预创建空闲 worker |

### 9.4 网络策略

- 默认拒绝所有 ingress/egress。
- worker egress 仅允许：模型网关、MCP 网关、产物存储、OTel collector、DNS。
- 禁止访问：公网、K8s API、IMDS、其他 namespace、数据库。
- 控制面 egress 仅允许：Postgres、Redis、对象存储、IdP、模型网关、通知。
- 入站仅 ingress → gateway；内部服务 mTLS。

### 9.5 CI/CD

```text
PR → lint/type/test → build image → SBOM/sign/scan → push
   → deploy staging → 集成/契约/golden replay → 压测
   → 人工审批 → canary 5% → 25% → 100% → 观察 → 完成
                         └── 指标异常 → 自动回滚
```

- 数据库迁移：expand-contract，先加列后删列；迁移与应用解耦。
- 配置：GitOps（Argo CD/Flux）；禁止手工改生产。
- 镜像：固定 digest；每次发布记录 DSH 版本、bundle 版本、prompt 版本。
- 回滚：应用回滚 < 5 分钟；数据迁移回滚预案单独演练。

### 9.6 私有化部署

- 同一套镜像 + Helm umbrella chart；离线 registry + 离线依赖包。
- 客户提供 K8s、Postgres、Redis、对象存储、IdP、KMS；平台不假设公有云。
- 无外网模式：模型网关指向客户内网模型；禁用遥测外发；License 离线校验。
- 升级包签名；客户窗口灰度；回滚包保留两个版本。

---

## 10. 可观测与运维

### 10.1 SLI/SLO

| SLI | SLO | 告警 |
| --- | --- | --- |
| API 可用性 | 99.9% / 月 | 错误预算燃烧率 |
| 提交 p95 | < 300ms | 5 分钟窗口 |
| 事件落库 p95 | < 1s | 5 分钟窗口 |
| worker 启动 p95 | < 8s（预热 < 2s） | 10 分钟窗口 |
| 任务成功率 | ≥ 85% | 1 小时窗口 |
| 审批通知 p95 | < 60s | 15 分钟窗口 |
| 回滚时长 | < 5min | 发布时 |

### 10.2 可观测三件套

- **Metrics**：RED（Rate/Error/Duration）+ USE（Utilization/Saturation/Errors）；按租户、run、worker、模型、工具维度。
- **Logs**：结构化 JSON；`trace_id`、`tenant_id`、`run_id`；不记 prompt 全文/密钥/PII；保留 30 天热、180 天冷。
- **Traces**：OTel；span 链 `gateway → orchestrator → worker → DSH turn → tool → model/MCP`；traceparent 透传；采样率按租户配置。
- **LLM 观测**：Langfuse 记录 prompt/response/token/cost/eval；敏感字段脱敏；可关闭。

### 10.3 关键告警

| 告警 | 条件 | 动作 |
| --- | --- | --- |
| 队列积压 | 最老任务 > 5min | 扩容 worker / 降级 |
| 审批积压 | 待审批 > 50 或超 SLA | 通知审批人/升级 |
| worker 启动失败 | 失败率 > 5% | 回滚镜像/检查节点 |
| 事件写入延迟 | p95 > 3s | 检查 Postgres/分区 |
| 模型网关错误 | 5xx > 2% | 切换供应商/降级 |
| 成本异常 | 小时成本 > 预算 150% | 限流/告警 |
| 越权尝试 | 任何跨租户拒绝 | 安全告警 |
| 审计链断裂 | 校验失败 | P1 事件 |

### 10.4 Runbook（摘要）

| 症状 | 诊断 | 处置 |
| --- | --- | --- |
| run 卡在 running | 查租约/心跳/worker 日志 | 过期重调度；必要时取消 |
| 审批卡住 | 查 SLA/审批人/通知 | 升级；失败关闭 |
| worker 崩溃循环 | 查镜像/资源/DSH 版本 | 回滚；隔离节点 |
| 事件重复 | 查幂等键/唯一约束 | 去重；修工具契约 |
| 跨租户 404/403 异常 | 查 token claim/RLS | 安全事件流程 |
| 模型超时 | 查网关/供应商/配额 | 降级/重试/切换 |

### 10.5 FinOps

- 成本维度：租户、run、模型、工具、存储、人工审批时长。
- 预算：租户月预算 + run 预算；超预算告警/限流，不自动扣款。
- 优化：模型路由（小模型优先）、缓存、上下文压缩、批处理、闲时调度。
- 账单：按 token/工具调用/存储/席位出账；每月对账，差异 < 1%。

---

## 11. 评测与发布

### 11.1 测试金字塔

| 层 | 内容 | 频率 |
| --- | --- | --- |
| 单元 | 状态机、幂等、权限、事件映射 | 每次提交 |
| 契约 | adapter ↔ DSH、工具 schema、MCP、API | 每次提交 |
| Golden replay | 固定事件流重放，投影一致 | 每次提交 |
| 集成 | 控制面 + worker + DB + 网关 | 每日 |
| 评测 | 20–30 条领域任务 | 每次发布 |
| 混沌 | worker 崩溃、DB 延迟、网关故障 | 每周 |
| 安全 | 注入、越权、逃逸、供应链 | 每次发布/季度 |

### 11.2 评测集

- 20–30 条任务，覆盖：读改文件、检索引用、多步工具、审批、拒绝、超时、越权、注入。
- 指标：任务成功率、工具正确率、引用准确率、平均轮次、p95 时延、单任务成本、安全违规数。
- 判分：规则 + 人工抽检；LLM-as-judge 仅作辅助，需与人工校准。
- 置信区间：20 条任务 70% 成功率的 95%CI 约 48–86%；发布门禁要看区间下界，不只看点估计。
- 评测即代码：任务、fixture、判分脚本入库；版本与 prompt/工具绑定。

### 11.3 发布门禁

| 门禁 | 条件 |
| --- | --- |
| G0 | 8–10 个 spike 通过；TCO 可接受；威胁模型签字 |
| G1 | 任务成功率 ≥ 70%；p95 启动 < 8s；无 P0 安全；单 run 成本达标 |
| G2 | 跨租户越权 0；API 99.9%；审批 SLA 达标；审计完整率 100% |
| G3 | 500 并发压测通过；DR 演练通过；渗透测试通过 |

- 灰度：5% → 25% → 100%；每步观察 30 分钟；错误率/成本/时延任一超阈值自动回滚。
- 回滚：镜像、bundle、prompt、工具 schema 均可独立回滚；数据库迁移向前兼容。

---

## 12. 关键架构决策（ADR）

| # | 决策 | 理由 | 代价 | 状态 |
| --- | --- | --- | --- | --- |
| ADR-01 | DSH 是 runtime kernel，不是 platform | 桌面/单机假设与多租户冲突；控制面是护城河 | 需要 adapter | Accepted |
| ADR-02 | 每 run 一个容器 worker | 进程边界即安全边界；故障隔离 | 冷启动，需要预热 | Accepted |
| ADR-03 | 控制面拥有 session/event/approval/tenant | 崩溃可恢复、审计唯一来源 | 事件传输复杂度 | Accepted |
| ADR-04 | 审批外置，park/resume | 双人/SLA/移动审批；不占 Pod | 需要 checkpoint | Accepted |
| ADR-05 | 领域能力 MCP-first | 解耦、可复用、可独立升级 | MCP 协议开销 | Accepted |
| ADR-06 | 模型统一走网关 | 密钥不落 worker、预算/路由集中 | 多一跳 | Accepted |
| ADR-07 | 事件溯源 + 幂等 + fencing | 重试不重复副作用；旧 worker 不能写 | 工具契约要求高 | Accepted |
| ADR-08 | DSH 锁版本 + 契约测试 + 季度升级 | rc 接口会变 | 升级工作量 | Accepted |
| ADR-09 | 先买后建 | 只自研差异化 | 组件集成/许可成本 | Accepted |
| ADR-10 | LangGraph/LangSmith 可选，不进核心 | 避免闭源/框架锁定 | 能力上限略低 | Accepted |
| ADR-11 | 多租户共享 schema + RLS + 租户级 KMS | 成本/运维可控 | 需要严格测试 | Accepted |
| ADR-12 | SaaS 与私有化同一套镜像 | 避免两套代码 | 配置面复杂 | Accepted |

---

## 13. 路线图、投入与治理

### 13.1 阶段计划

> 执行顺序以 [27 渐进式实施计划](27-lighthouse-to-platform-plan.md) 为准：先用 1–2 个灯塔流程 + 四条共享护栏，达到阈值后再产品化；下表是目标态阶段划分，不是第一年的执行顺序。

| 阶段 | 时间 | 范围 | 交付物 | 门禁 |
| --- | --- | --- | --- | --- |
| Phase 0 | 0–4 周 | 技术验证、威胁模型、TCO | 8–10 个 spike 报告；ADR；预算 | G0 |
| Phase 1 | 1–4 月 | 单租户 MVP，一个领域，20–50 用户 | 6 模块 + 网关 + 观测 + 知识 + 沙箱；评测集 | G1 |
| Phase 2 | 4–8 月 | 多租户、SSO/SCIM、RBAC、配额、计费、双人审批、审计导出 | 多租户平台；隔离测试；账单 | G2 |
| Phase 3 | 8–12 月 | 500 并发、DR、私有化、FinOps、Agent 市场 | 规模化平台；DR/渗透报告 | G3 |

### 13.2 团队与投入

| 角色 | 人数 | 主要职责 |
| --- | --- | --- |
| 平台架构师 | 1 | 架构、ADR、跨团队 |
| 后端（控制面） | 2 | 6 模块、API、事件 |
| 后端/Worker | 1–2 | adapter、DSH、bundle、工具 |
| 前端 | 1 | 工作台、审批、审计台 |
| SRE | 1 | K8s、CI/CD、可观测、DR |
| 安全 | 0.5–1 | 威胁模型、渗透、合规 |
| PM/领域 | 0.5–1 | 场景、评测、验收 |

- 总投入约 30 人月；不含模型 token 与基础设施。
- 预算科目：人力、云资源、商业 License（Langfuse EE/LiteLLM EE 可选）、安全测评、培训。

### 13.3 治理

- **架构评审委员会（ARB）**：每月一次；审 ADR、跨组件变更、技术债。
- **安全评审**：新工具/新数据源/新租户模型必须过威胁建模。
- **模型风险**：模型/提示/工具变更走评测门禁；高风险场景人工复核。
- **变更 Advisory**：生产变更窗口、回滚预案、灰度计划。
- **指标复盘**：季度看 SLO、成本、评测、事故、客户满意度。

---

## 14. 风险与 Go/No-Go

### 14.1 主要风险

| 风险 | 概率 | 影响 | 应对 | Owner |
| --- | --- | --- | --- | --- |
| DSH rc 接口破坏 | 高 | 中 | 锁版本、adapter 隔离、契约测试、季度升级 | 平台架构 |
| 上游停更/路线变化 | 中 | 高 | 退出预案、fork 预算、headless 备选 | 平台负责人 |
| 容器逃逸 | 低 | 极高 | gVisor/Kata、非 root、网络拒绝、渗透 | 安全 |
| 跨租户越权 | 中 | 极高 | RLS、租户级密钥、隔离测试、红队 | 安全/后端 |
| 审批瓶颈 | 高 | 中 | park/resume、SLA 升级、移动审批、双人策略 | 产品/领域 |
| 成本失控 | 中 | 高 | 预算、路由、缓存、配额、FinOps | 平台/SRE |
| 模型供应商故障 | 中 | 高 | 网关多路由、降级、缓存 | SRE |
| 关键人依赖 | 中 | 中 | 文档、轮岗、外部支持 | 平台负责人 |
| 评测集失真 | 中 | 高 | 人工校准、置信区间、盲测 | 领域 |
| 数据驻留不合规 | 低 | 极高 | region 绑定、私有化、合同 | 合规 |

### 14.2 Go/No-Go 十问

1. 是否有明确的领域 owner 和可验收任务？
2. 当前模型能否达到 ≥ 70% 任务成功率？
3. 是否有 30 人月、12 个月的预算与团队？
4. 安全能否接受「容器 + 策略沙箱」和 DSH rc？
5. 是否有 TS/K8s/Postgres 能力的平台团队？
6. 第一年是否真的需要多租户？
7. 是否有数据驻留/私有化要求？
8. 是否有审批/审计的负责人和流程？
9. 是否有模型网关与供应商策略？
10. 如果 DSH 停更，是否有退出方案？

**任何一项关键「否」，先回到单点方案，不要启动平台工程。**

### 14.3 改推荐的触发条件

| 情景 | 改推荐 |
| --- | --- |
| 仅内部单租户、3–6 个月上线 | Bisheng 或 Dify CE + 组件，不自研平台 |
| 强监管、必须全 OSS、不接受 rc | Bisheng + OSS 组件 |
| 纯确定性流程 | Temporal + 工作流引擎 |
| 团队 <3 人、无 TS/容器能力 | 买托管平台或直接用 DSH Desktop |
| 需要强图编排/HITL、Python 团队 | LangGraph 作编排库 + 自研控制面 |
| 只做知识问答/RAG | RAGFlow + 轻量 Agent |

---

## 15. 附录

### 15.1 API 草案

```http
POST /v1/runs
Authorization: Bearer <token>
Idempotency-Key: <uuid>
Content-Type: application/json

{
  "workspace_id": "w_123",
  "agent": "banking-compliance@1.4.0",
  "input": {"case_id": "c_789", "task": "review"},
  "priority": "normal"
}
```

```http
GET  /v1/runs/{run_id}
GET  /v1/runs/{run_id}/events        # SSE, Last-Event-ID
POST /v1/runs/{run_id}/cancel
POST /v1/approvals/{approval_id}/decision
GET  /v1/artifacts/{artifact_id}     # 302 → 预签名 URL
POST /internal/runs/{run_id}/events:batch
POST /internal/workers/{worker_id}/heartbeat
```

### 15.2 事件示例

```json
{
  "event_id": "01J8Z9K3",
  "tenant_id": "t_123",
  "run_id": "r_456",
  "seq": 17,
  "producer_epoch": 2,
  "schema_version": 1,
  "type": "tool/call",
  "ts": "2026-12-02T21:01:02.345Z",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "idempotency_key": "r_456:17",
  "payload": {
    "tool": "mcp__banking-a__kb_search_ab12cd34",
    "args_digest": "sha256:...",
    "approval_required": false
  }
}
```

### 15.3 术语

| 术语 | 含义 |
| --- | --- |
| Agent | 被授予角色、工具、知识、交付规范的受控执行者 |
| Harness | 把模型变成可靠执行者的运行时 |
| Platform | 把 Harness 变成可运营产品的外壳 |
| Run | 一次任务执行，最小计费/审计单位 |
| Park | 审批期间释放 worker，保存执行态 |
| Fencing | 用单调 token 阻止旧 worker 写新状态 |
| Golden replay | 固定事件流重放，验证投影一致性 |

### 15.4 参考

- 内部：[25 企业蓝图](25-enterprise-blueprint.md)、[15 技术设计](15-option-c-technical-design.md)、
  [16 实施方案](16-implementation-plan.md)、[14 选型](14-harness-platform-selection.md)。
- DSH：`@deepseek-ai/dsh@0.2.2-rc.5` 安装包内文档；升级前跑 `labs/verify.py` 与契约测试。
- 组件：LiteLLM、ContextForge、Langfuse、RAGFlow、E2B、Temporal、LangGraph 官方文档。

### 15.5 30 天启动清单

- [ ] 第 1 周：定 ADR-01/02/03；选领域与基线指标；组 6 人核心团队。
- [ ] 第 2 周：搭 DSH worker + 控制面骨架；接 LiteLLM、Langfuse、RAGFlow、Keycloak。
- [ ] 第 3 周：实现 run 状态机、事件库、审批桥；跑 10 条评测任务。
- [ ] 第 4 周：威胁建模、压测、TCO；开 G0 评审，决定 go/no-go。
