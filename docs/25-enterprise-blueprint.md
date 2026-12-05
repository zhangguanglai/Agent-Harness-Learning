# 25 · 企业架构师蓝图：用 DSH 搭建企业级 Agent 平台

> 读者：企业架构师、技术负责人、平台负责人。
> 目标：先把「DSH 是什么」讲清楚，再给出一套可落地、可验收、可运营的企业级建设方案。
>
> 事实基线：2026-12-02 本机安装的 `@deepseek-ai/dsh@0.2.2-rc.5`（MIT，Node ≥ 24.9）。
> DSH 仍在 rc 阶段，包名与接口以该版本为准；升级前先跑契约测试。
>
> 配套阅读：[14 选型](14-harness-platform-selection.md)、[15 技术设计](15-option-c-technical-design.md)、
> [16 实施方案](16-implementation-plan.md)、[26 平台架构](26-enterprise-agent-platform-architecture.md)、
> [19 容器](19-s0-container.md)、[20 追踪](20-otel.md)、
> [21 鉴权](21-s2-auth-tenancy.md)/[23 S2 正式项](23-s2-full.md)、[22 CI](22-ci.md)、
> [24 产物](24-s3-artifacts.md)。

## 0. 一页纸结论

**用 DSH 做「运行时」，不要用它做「平台」。**

1. DSH 已经把 Agent 运行时里最难写对的部分——循环、工具、沙箱策略、审批、会话投影、
   上下文压缩、子代理、MCP、遥测——做成了可组合的插件。自研这些相当于重写 12–18 人月，
   而且大概率写得更差。
2. DSH 的定位是**单机/桌面优先的通用 Agent 运行时**，不是多租户 SaaS 控制面。
   租户、配额、计费、企业审批流、容器编排、审计导出，必须自己建。
3. 正确的形状是**插件化混合**：每 run 一个容器 worker，里面跑锁定版本的 DSH +
   领域 bundle；容器外是自研控制面，负责身份、调度、会话、审批、模型网关、评测与运维。
   两者只通过三处接触：worker 镜像里的 DSH 版本、领域 bundle 的 patch、SDK/headless 调用面。

一页图：

```
┌──────────────────── 体验层 ────────────────────┐
│ 领域工作台 · IM · IDE/ACP · OpenAPI             │
└───────────────────────┬────────────────────────┘
                        │ OIDC / SSE / Webhook
┌──────────────────── 控制面（自研，多副本）────────────────────┐
│ Gateway（认证、租户、限流、幂等）                              │
│ Orchestrator（队列、状态机、租约、重试、取消、配额）            │
│ Session/Event（只追加事件、投影、归档、审计导出）               │
│ Approval（工单、双人审批、SLA 升级、失败关闭）                  │
│ Model Gateway（路由、降级、预算、缓存、密钥）                   │
│ Knowledge / Artifact / Eval / Cost（领域数据与质量）            │
└───────────────────────┬────────────────────────────────────────┘
                        │ 调度 HTTP/JSON；事件 SSE 回传
┌──────────────────── 运行时（每 run 一个容器）─────────────────┐
│ dsh-worker（Node sidecar）                                     │
│   └─ dsh --profile sdk（JSON-RPC/stdio）                       │
│       ├─ 领域 bundle：工具 / preset / skill / 权限预设         │
│       ├─ MCP sidecar：知识库、案件、产物、业务系统              │
│       └─ 沙箱策略：路径、命令、网络                             │
│ 只读根 · 非 root · 工作区卷 · 默认禁网 · 资源限额               │
└───────────────────────┬────────────────────────────────────────┘
                        │
┌──────────────────── 数据与治理 ────────────────────┐
│ Postgres（租户/运行/事件/审批/账本）· 对象存储（产物/归档）      │
│ 检索索引 · OTel Collector · 审计库 · 密钥管理（Vault/KMS）      │
└────────────────────────────────────────────────────┘
```

五个关键数字（按单租户峰值 50 并发、平台 500 并发估算）：

| 项 | 目标 |
| --- | --- |
| S0 验证 | 2 周，5 项 spike，全过才继续 |
| S1 单租户 MVP | 8 周，内测 20 人，任务成功率 ≥ 70% |
| S2 多租户 | 10 周，跨租户越权 0，账单可对账 |
| 团队 | 6–8 人，约 30 人月到 S3 |
| 容量 | 500 并发 ≈ 700 vCPU（70% 利用率），worker 预热池 10% |

---

## 1. 先把三个词分开：Agent、Harness、Platform

很多「企业级 Agent」项目失败，不是模型不够强，而是把这三层混成了一层。

| 层 | 回答的问题 | 交付物 | 典型失败 |
| --- | --- | --- | --- |
| **Agent** | 谁、做什么、做到什么算好 | 角色、SOP、领域工具、知识库、交付物模板、评测集 | 只会聊天，交付不了可验收的文件 |
| **Harness** | 怎么循环、怎么调工具、怎么停、怎么恢复 | 循环、工具协议、权限沙箱、会话、压缩、子代理、遥测 | demo 能跑，崩溃丢任务，越权拦不住 |
| **Platform** | 谁能用、用多少、出事怎么办 | 身份、租户、配额、审批、审计、计费、SRE | 单机好用，多租户越权，成本失控 |

放到企业语境里：

- **企业级 Agent** = 一个被授予业务角色、领域工具、知识与交付物规范的受控执行者。
  它不是一段 prompt，而是一个**版本化包**：preset + skills + tools + knowledge + policy + eval。
- **Agent Harness** = 把模型变成可靠执行者的运行时。它决定「模型能做什么、不能做什么、
  做完怎么证明」。
- **Agent Platform** = 把 Harness 变成可运营产品的外壳。它决定「谁能用、用多少、出事谁负责」。

判断一个方案是不是「企业级」，不要看功能清单，看六条可验收承诺：

| 维度 | 承诺 | 验收指标 |
| --- | --- | --- |
| 可靠性 | 进程崩溃不丢状态，重试不重复副作用 | 恢复成功率、重复副作用次数 = 0 |
| 安全 | 每个副作用可归因到「谁、什么权限、谁批准」 | 审计覆盖率 100%、越权事件 0 |
| 性能 | 并发可控、时延可预测、有背压 | P95 时延、队列深度、拒绝率 |
| 成本 | 单任务可预算、可归因、可优化 | 每任务 token/金额、超预算率 |
| 可运维 | 可灰度、可回滚、可观测、可告警 | 回滚时长、MTTR |
| 可扩展 | 工具/模型/入口可插拔且版本化 | 新工具接入工时、破坏性变更次数 |

再记住三条不变量，后面所有设计都从它推导：

1. **每个副作用可归因**：租户、用户、会话、工具、参数、审批人、结果，一个都不能少。
2. **每次执行可取消、可超时、可重试**：重试必须幂等，否则明确标记「不可重试」。
3. **每次变更可回滚**：模型、提示、工具 schema、Skill、策略，全部版本化，可灰度、可回退。

---

## 2. DSH 是什么

### 2.1 一句话与事实基线

DSH（DeepSeek Harness）是一个 **MIT 许可、TypeScript 实现、以 Cordis 插件容器为核心的通用
Agent 运行时**。它把 Agent 循环、工具、沙箱、审批、会话、压缩、子代理、MCP、遥测做成
可组合的插件，再用 **profile / bundle** 把这些插件组织成不同产品形态（Web、Headless、SDK、ACP）。

| 事实 | 值 |
| --- | --- |
| 包名/版本 | `@deepseek-ai/dsh@0.2.2-rc.5` |
| 许可 | MIT |
| 运行时 | Node.js ≥ 24.9 |
| 规模 | 安装清单里 60+ 个 `@deepseek-ai/dsh-*` 包，按域拆分 |
| 组织方式 | 「Everything is a Plugin」：Cordis 插件容器 + profile/bundle patch 层 |
| 入口 | `web`、`headless`、`sdk`、`acp`，Desktop 另有 Electron 宿主 |
| 状态 | rc 阶段，接口仍可能变；必须锁版本、做契约测试 |

### 2.2 它已经提供了什么

按企业能力域归纳（包名来自安装清单，细节以该版本源码/文档为准）：

| 能力域 | 代表包/机制 | 企业用法 |
| --- | --- | --- |
| 代理循环 | `dsh-agent`、`dsh-agent-loop`、`dsh-goal`、`dsh-plan-mode` | 任务循环、停止条件、目标推进、计划模式 |
| 工具 | `dsh-tool-bash/pwsh/fs/fs-search/web/skill/todo/subagent/workflow/schedule/present/ask-user` | 文件、命令、检索、委派、定时、交付物 |
| 沙箱与权限 | `dsh-sandbox-local`、`dsh-sandbox-policy`、`dsh-fs-sandbox`、`dsh-bash-sandbox`、`dsh-pwsh-sandbox` | 路径/命令/网络策略，工具执行边界 |
| 审批 | `dsh-user-approval`、`dsh-permission-presets`、`dsh-authorization` | 危险动作人工确认、权限预设 |
| 会话 | `dsh-session`、`-persistence-jsonl`、`-projection`、`-query-sqlite`、`-checkpoint-policy` | 持久化、投影、查询、断点 |
| 上下文 | `dsh-compaction-basic`、`-tool-result-pruner`、`-image-offload`、`dsh-token-meter` | 压缩、裁剪、图片卸载、计量 |
| 多代理 | `dsh-subagent`、`-spawn/fork-in-process`、`dsh-agent-team`、`dsh-workflow-ptc` | 隔离上下文、并行、团队任务 |
| 扩展 | `dsh-mcp-client`、`dsh-mcp-resources`、`dsh-plugin-manager`、bundle 机制 | 接企业系统、装领域能力、组合产品 |
| 可观测 | `dsh-otel`、`dsh-session-telemetry-otel` | OTLP 追踪、会话遥测 |
| 前端 | 大量 `dsh-client-ui-*` | 会话、审批、计划、轨迹、任务、技能面板 |

这张表的含义是：**企业不需要从零写一个 Harness**。你需要的领域差异，大部分可以落在
bundle（工具、preset、权限、skill）和控制面（租户、配额、审批流、审计）上。

### 2.3 组合模型：profile、bundle、plugin、preset

DSH 的扩展不是「改内核」，而是「叠加 patch 层」。理解这四个词，就理解了它的架构：

```
profile（例如 prod）
 ├─ bundle: @deepseek-ai/dsh-base          # 基础能力
 ├─ bundle: @deepseek-ai/dsh-sdk-app       # SDK/JSON-RPC 入口
 ├─ bundle: @your-org/banking-a            # 领域 bundle（工具、preset、skill）
 └─ cordis.patch.yml                        # 你自己的覆盖层
```

- **plugin**：一个 Cordis 插件，提供 service、监听 event、注册 tool，有 Config schema。
- **bundle**：一组插件行的 patch 层，npm 包里通过 `dsh.bundle` 导出。它决定「装哪些能力」。
- **profile**：有序的 bundle 列表 + 用户 patch。它决定「这个产品形态长什么样」。
- **preset / skill**：领域身份与程序性记忆。preset 决定 system prompt、工具面、权限档；
  skill 决定「这类任务按什么步骤做」。

叠加顺序（后面的覆盖前面的）：

```
bundles（按 dsh.profile.bundles 顺序）
  → profile 的 cordis.patch.yml
  → $DSH_HOME/cordis.patch.yml
  → --patch 覆盖层
```

两个工程要点：

1. **整行替换**：patch 覆盖某一行时是替换整个 `config`。例如覆盖 `permission` 行，
   预设表要写全，不能只写一半。
2. **bundle 解析**：先从 DSH 安装目录找内置 bundle，再从 profile 的 `node_modules` 找
   第三方 bundle。领域 bundle 应作为独立 npm 包发布，而不是塞进 DSH 安装目录。

一个最小的领域 patch（来自本仓库 S0 验证件）：

```yaml
- insert:
    - id: mcp-banking-a
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: banking-a
        transport: stdio
        command: python3
        args: ['-m', 'domain.banking_a.mcp_server']
        failOnStartupError: true

- id: permission
  config:
    presets:
      compliance-review: { sandbox: workspace-write, approval: ask }
      compliance-batch:  { sandbox: workspace-write, approval: never }
    defaultPreset: compliance-review
```

### 2.4 四种入口，四种用法

| 入口 | 命令 | 适用 | 企业注意 |
| --- | --- | --- | --- |
| Headless | `dsh --profile headless "任务"` | 批处理、CI、一次性任务 | 一次 fresh session，打印最终答案后退出；适合做 worker 的兜底 |
| SDK | `dsh --profile sdk` | 控制面驱动 worker | 一行一帧 JSON-RPC over stdio；**没有 cancel RPC**，取消靠关闭进程 |
| ACP | `dsh --profile acp` | IDE/自动化客户端 | 适合研发场景，不适合作为多租户 API |
| Web | `dsh web` | 单用户 GUI、内部试用 | 回环监听 + 启动令牌；可反代，但不要直接当多租户前端 |

**Web 入口的边界要特别说清楚**：`dsh --profile web` 默认只监听回环地址，打印的 URL 带
进程凭证；它支持 `--public-url`、`--trusted-host`、`--tls-cert/--tls-key` 放在反向代理后，
供一个可信团队使用。但它的身份模型是「单用户 + 工作区」，不是「租户 + 用户 + 配额」。
多租户产品必须自己在前面加控制面，不能把 `dsh web` 直接暴露给租户。

### 2.5 它不提供什么

这张表决定你真正要自研的部分，也是选型时最容易低估的成本：

| 缺口 | 后果 | 谁来补 |
| --- | --- | --- |
| 多租户 | profile/workspace/session 是单机语义 | 控制面：租户、namespace、卷、密钥隔离 |
| 配额与计费 | 只有 token 计量，没有预算/结算 | 控制面：并发/日 token/日运行配额 + 账本 |
| 企业审批流 | 有 approval UX，没有双人/工单/SLA | Approval Service：策略、升级、失败关闭 |
| 领域数据面 | 没有你的知识库、案件、SOP | Knowledge/Artifact + MCP server |
| 容器级隔离 | sandbox 是策略 + 本地实现 | 平台：每 run 容器/微虚机 + 网络策略 |
| 服务化运维 | 桌面优先，无队列/多副本/灰度 | K8s + 队列 + GitOps + SRE |
| 模型网关 | 单 provider 适配，无企业级路由 | Model Gateway：路由、降级、预算、密钥 |
| 审计导出 | 有会话日志，没有合规取证包 | 事件哈希链 + 导出/验签 + 保留策略 |

还有两个实现事实，架构评审时一定要写进风险清单：

- **SDK 没有取消方法**。官方语义是「客户端关闭 runtime 进程放弃一轮」。所以 worker 的
  `POST /cancel` 必须实现为**杀进程组/销毁容器**，并处理 10 秒强杀与终态回收。
- **工具名会被规范化**。MCP 工具 `kb.search` 在模型侧可能变成
  `mcp__banking-a__kb_search_<短哈希>`；权限规则与评测断言要用**前缀匹配**，不要写死全名。

---

## 3. 企业参考架构

### 3.1 分层与职责

| 层 | 组件 | 职责 | 不做什么 |
| --- | --- | --- | --- |
| 体验层 | 工作台、IM、IDE/ACP、OpenAPI | 任务提交、进度、审批、产物预览 | 不直接调模型、不直接执行工具 |
| 控制面 | Gateway、Orchestrator、Session/Event、Approval、Model Gateway、Knowledge、Artifact、Eval | 身份、租户、调度、状态、审批、预算、审计 | 不跑 Agent 循环、不执行 bash |
| 运行时 | 每 run 一个 worker 容器，内含 DSH + 领域 bundle + MCP sidecar | 循环、工具、上下文、沙箱策略 | 不持有长期密钥、不直接写生产库 |
| 数据面 | Postgres、对象存储、检索索引、OTel、审计库 | 事实来源、产物、追踪、取证 | 不被 worker 直接写（控制面单写） |

三个关键边界：

1. **执行与编排分离**：worker 无状态，状态在控制面。这样才能水平扩、崩溃重调度。
2. **沙箱是独立进程/容器边界**：bash 永远不在 API 进程里执行。DSH 的 sandbox 是策略层，
   容器/微虚机是平台层，两层叠加才够。
3. **事件是事实来源**：`run.queued / leased / started / step / tool_call / tool_result /
   approval.requested / approval.resolved / artifact.written / compaction / run.succeeded /
   run.failed / run.cancelled / run.timed_out` 写入只追加事件表；状态是事件的投影。

### 3.2 一次任务的完整时序

```
1. 用户 → Gateway：POST /v1/workspaces/{ws}/runs，带 OIDC token 与 Idempotency-Key
2. Gateway：认证、解析 tenant、限流、幂等检查 → Orchestrator
3. Orchestrator：写 run.queued 事件，入队，返回 202 + run_id + events_url
4. Scheduler：租约（lease）一个 worker，POST /v1/runs（run_id、task、preset、limits、model 短期 token）
5. Worker：spawn `dsh --profile sdk`，initialize(cwd)，session/prompt
6. DSH：循环 → 模型请求 → 工具调用（领域工具/MCP/文件）→ 事件逐条回传
7. Worker → 控制面：SSE/JSON 事件；控制面单写事件表，更新投影
8. 危险动作：DSH 发 approval/request → worker 转控制面工单 → run 进入 waiting_approval
9. 审批人决定 → approval.resolved → worker 回 allowed-once/rejected → 继续或终止
10. 结束：产物写 Artifact Service，成本入 usage_ledger，终态事件落库，审计可导出
```

### 3.3 多租户模型

不要试图把租户塞进 DSH 进程。正确做法是**进程外隔离**：

| 隔离层 | 手段 |
| --- | --- |
| 身份 | OIDC/SAML + SCIM；token claim 里的 `tenant_id` 是唯一可信来源 |
| 计算 | 每租户 namespace；每 run 一个 Pod/容器；非 root、只读根、seccomp |
| 网络 | 默认拒绝；egress 仅放行模型网关与注册的 MCP endpoint；DNS 白名单 |
| 存储 | 租户前缀 + 行级安全（RLS）；工作区卷按 run 挂载；产物内容寻址 |
| 密钥 | 每租户独立 secret；worker 只拿 15 分钟短期 token |
| 检索 | 租户级 collection，检索强制 `tenant_id` 过滤 |
| 配额 | 租户并发、日 token、日运行数；超限 429 + `Retry-After` |
| 观测 | 指标按 tenant 打标签（注意基数）；成本按租户/用户/run 归集 |

### 3.4 一个领域 Agent 由什么组成

把「领域 Agent」当成一个可发布、可回滚的包，而不是一段提示词：

| 组成 | 内容 | 版本化 |
| --- | --- | --- |
| preset | 角色、system prompt、工具面、权限档、模型路由 | `preset@1.2.0` |
| skills | SOP、检查清单、报告模板、领域术语 | `skill@x.y.z` |
| tools | 轻量工具写 DSH tool 包；重工具走 MCP server | `tool schema v1` |
| knowledge | 法规、制度、历史案例；带引用 id | 文档版本 + chunk 版本 |
| policy | 只读/可写/需审批三档；高危动作双人审批 | `policy@x.y.z` |
| eval | 20–100 条真实任务 + 可执行验收 | 随包发布 |

**领域能力优先做成 MCP server**：可独立部署、独立升级、可被其他 Agent 复用；
只有需要深度集成 DSH 上下文（例如自定义事件、hook、UI 呈现）时，才写 tool 包。

---

## 4. 十三条架构决策（ADR 摘要）

| # | 决策 | 理由 | 代价 |
| --- | --- | --- | --- |
| D1 | **每 run 一个容器 worker**，DSH 不承载多租户 | 进程边界即安全边界；桌面/单机假设与 SaaS 冲突 | 冷启动开销，需要预热池 |
| D2 | **控制面拥有会话与事件**，worker 只产事件 | 崩溃可恢复、审计唯一来源、跨副本一致 | 事件要可靠传输（SSE + 落库 + 断点） |
| D3 | Worker 对外 **HTTP/JSON**，内部 **DSH SDK stdio JSON-RPC** | 不把 stdio 暴露给控制面；sidecar 负责翻译 | 多一层 adapter |
| D4 | **审批外部化**：DSH 的 ask 转控制面工单 | 双人审批、SLA、移动端、审计 | 需要失败关闭与超时策略 |
| D5 | 领域能力优先 **MCP server**，深度集成才写 tool 包 | 解耦、可独立升级、可复用 | MCP 协议开销与版本管理 |
| D6 | **模型统一走 Model Gateway** | 密钥不落 worker、预算与路由集中、可审计 | 多一跳，需要流式透传 |
| D7 | **事件为事实来源**，run 状态是投影 | 恢复 = 重放；审计 = 同一条流 | 事件表增长，需要归档 |
| D8 | **副作用幂等键** = `run_id + tool_call_index` | 重试不重复写文件/发消息 | 工具必须支持幂等键 |
| D9 | **版本矩阵**：worker 镜像、DSH、bundle、preset、prompt、tool schema、policy | 出问题能精确定位与回滚 | 版本组合要管 |
| D10 | 私有化与 SaaS **同一套镜像 + 配置差异** | 避免两套代码 | 配置面要设计好 |

补充三条容易漏的：

- **D11 取消语义**：SDK 无 cancel RPC → worker 用「杀进程组/销毁容器」实现取消；
  控制面先发协作式 cancel，10 秒未终态则强杀。
- **D12 模型密钥**：worker 只拿短期 token；长期密钥只在 Model Gateway；
  日志与事件里不出现 prompt 全文与密钥。
- **D13 沙箱双层**：DSH 的路径/命令策略负责「做什么」，容器/网络策略负责「逃不出去」。

---

## 5. 安全、合规与治理

### 5.1 身份与权限

- **人**：OIDC Authorization Code + PKCE；企业侧接 Entra ID/Okta/Keycloak；SCIM 同步用户与组。
- **服务**：mTLS + 短期 token；worker 不持有长期凭据；控制面到 worker 双向认证。
- **授权**：RBAC 管「角色能做什么」，ABAC 管「这个案件/这个租户能不能访问」；
  策略即代码，进 git，可 review、可测试、可灰度。
- **审批**：`tool + action + risk_level` → 审批链；失败关闭（审批服务不可用时一律拒绝）。

一个可落地的审批矩阵：

| 风险 | 例子 | 审批 |
| --- | --- | --- |
| 低 | 读知识库、生成草稿 | 自动，留事件 |
| 中 | 写工作区、生成对外文件 | 1 人审批 |
| 高 | 对外提交、删除、批量修改 | 2 人审批 + 完整上下文留痕 |
| 禁止 | 导出密钥、绕过审计、访问其他租户 | 策略直接拒绝 |

### 5.2 执行隔离

| 措施 | 值/做法 | 防什么 |
| --- | --- | --- |
| 非 root | uid 10001 | 逃逸后的权限 |
| 只读根 | `--read-only` + tmpfs `/tmp` | 篡改镜像内文件 |
| 去能力 | `--cap-drop ALL`、`no-new-privileges`、seccomp | 提权 |
| 资源限额 | pids、memory、CPU、墙钟超时、输出字节 | fork 炸弹、资源争抢 |
| 工作区 | 唯一可写挂载；产物走 Artifact Service | 产物与镜像分离，便于审计 |
| 网络 | 默认拒绝 + egress 白名单 | 数据外流、SSRF |
| 更强隔离 | gVisor / Kata / Firecracker（按合规要求） | 内核级逃逸 |

注意「禁网」的精确表述：**工具执行默认无出网，仅放行模型网关与注册的 MCP**。
完全禁网时模型不可用，除非模型网关以 sidecar/localhost 方式放进同一网络命名空间。

### 5.3 数据、密钥与合规

- **数据分级**：哪些字段可进模型、哪些必须脱敏、哪些禁止出域；按租户/地区做数据驻留。
- **密钥**：Vault/KMS 注入；工具侧使用；绝不进入上下文、日志、事件、产物。
- **检索隔离**：租户级 collection；检索 API 强制 tenant 过滤；引用可回溯到文档版本。
- **留存与删除**：热 90 天在 Postgres，冷数据归档对象存储；删除请求要能定位并清除
  会话、记忆、产物、索引；事件溯源下用 tombstone 传播。
- **审计**：工具调用、审批、策略变更三类事件不可篡改；哈希链 + 导出包 + 验签；
  监管取证要能回答「谁、何时、看了什么上下文、批了什么、结果如何」。
- **提示注入**：外部内容标记为数据；工具结果不做指令；高危工具强制审批；
  数据/指令分离；固定红队语料回归。
- **模型风险**：模型卡、评测集、fallback 链、人工复核、引用与可解释性；
  监管场景（如金融）要把「模型输出」纳入现有模型风险管理流程，而不是另起一套。

### 5.4 供应链与版本

- 锁定 DSH 精确版本（例如 `0.2.2-rc.5`），禁用浮动 range；升级走季度窗口。
- 镜像签名（cosign）+ SBOM（syft）+ 漏洞扫描（trivy）；私有镜像仓库。
- bundle 签名与来源校验（official/community/private）；安装时校验 `engines.dsh` 兼容性。
- 版本矩阵至少覆盖：worker 镜像、DSH、bundle、preset、prompt、tool schema、policy、model route。
- **只通过三处接触 DSH**：① worker 镜像里的 DSH 版本；② 领域 bundle 的 patch；
  ③ SDK/headless 的调用面。其余全部自研，保证可替换。

---

## 6. 工程化部署

### 6.1 构建物

| 构建物 | 内容 | 备注 |
| --- | --- | --- |
| worker 镜像 | Node 24 + `dsh@pin` + 领域 bundle + `dsh-worker` sidecar + python3（MCP） | 只读根；`DSH_HOME` 放 tmpfs |
| 控制面镜像 | Gateway/Orchestrator/Session/Approval/Model Gateway | 多副本、无状态 |
| Helm chart | 控制面、worker、NetworkPolicy、PDB、ServiceMonitor | 私有化复用同一 chart |
| 配置包 | preset、skill、policy、prompt、模型路由 | 配置即代码，版本化 |

镜像分层的实测经验（来自 [19](19-s0-container.md)）：

- 只读根下 DSH 需要可写 `DSH_HOME`（放 `/tmp/dsh-home`）；
- tmpfs 必须 `exec`，否则原生模块 dlopen 报 `failed to map segment`；
- npm 全局安装的 native addon 需要软链到主包；
- MCP 的 `python` 命令要指向 `python3`；
- 镜像会到 GB 级（基础镜像 + Node + DSH + 领域依赖），要接受并优化分层缓存。

### 6.2 K8s 拓扑

| 组件 | 副本 | 资源/副本 | 扩缩容 |
| --- | --- | --- | --- |
| Gateway | 3 | 0.5C/512Mi | HPA CPU |
| Orchestrator | 2 | 1C/1Gi | HPA 队列深度 |
| Session/Approval | 2 | 1C/1Gi | HPA |
| Model Gateway | 3 | 1C/1Gi | HPA QPS |
| Worker | 动态 | 1C/2Gi | KEDA 按队列长度；预热池 10% |
| Postgres | 主 + 2 读 | 4C/16Gi | 垂直 + 分区 |
| 对象存储 | 托管 | — | — |
| OTel Collector | 2 | 0.5C/512Mi | HPA |

容量估算（500 并发 run）：500 × 1 vCPU = 500 vCPU，按 70% 利用率约 700 vCPU 集群；
worker 启动 p95 < 8s，预热池命中 < 2s。冷启动是体验杀手，预热池不是可选项。

### 6.3 调度、租约与恢复

- **队列**：Postgres `FOR UPDATE SKIP LOCKED`（10k run/天以内够用）；更高吞吐换 Redis Streams。
- **租约**：worker 每 5s 心跳；30s 无心跳 → 丢弃租约 → 重新排队（`attempts+1`）。
- **重试**：只重试基础设施失败（worker 崩溃、调度失败），不重试任务语义失败。
- **取消**：API 取消 → 状态 `cancelling` → 通知 worker → 10s 强杀容器 → `run.cancelled`。
- **崩溃恢复**：新 worker 从 checkpoint（DSH session JSONL 快照）或事件重放继续；
  副作用工具靠 `run_id + tool_call_index` 幂等键去重。
- **死信**：超过最大 attempts 的 run 进死信队列，告警并保留现场，不要静默丢弃。

### 6.4 网络与存储

- **NetworkPolicy**：default-deny；egress 仅模型网关、MCP endpoint、OTel collector、对象存储。
- **DNS**：白名单；禁止任意解析；出网走统一 egress gateway，便于审计与限流。
- **工作区**：`emptyDir` 或按 run 的 PVC；结束后产物上传、卷回收；不跨 run 复用。
- **产物**：内容寻址（hash 为 key）；元数据在 Postgres；下载走短期签名 URL。
- **备份**：Postgres PITR；对象存储版本化；每季度做一次恢复演练（RPO/RTO 要写进 SLO）。

### 6.5 CI/CD 与发布

```
PR: lint → unit → contract → golden replay → build → SBOM → scan
main: 镜像签名 → staging 自动部署 → 集成测试（真 worker + 假模型）
release: 评测门禁 → 灰度 5% 租户 → 对比成功率/成本 → 全量 → 保留回滚点
```

- **契约测试**：事件 schema、worker HTTP、审批回调、工具面。DSH 升级时先跑这一层。
- **Golden replay**：录制 SSE，回放断言投影与终态；不依赖真实模型。
- **评测门禁**：领域任务集通过率低于基线 3 个点 → 阻止发布。
- **灰度**：按租户/百分比路由 `worker_image + preset` 版本；异常一键回滚（改路由表即可）。
- **回滚**：镜像 + 路由表双回滚，目标 < 5 分钟；数据库迁移必须向后兼容。
- **环境**：dev（mock 模型）/ staging（真模型、单租户）/ prod（多租户）；配置差异只走 values。

### 6.6 私有化部署

- **同一套镜像 + 配置差异**：SaaS 与私有化不维护两套代码。
- **离线包**：镜像 tar + Helm chart + 依赖清单 + 许可证；无外网也能装。
- **模型**：内网 Model Gateway 或本地推理；egress 只放行内网地址。
- **遥测**：默认不外传；客户可选接入自己的 OTel collector。
- **升级**：离线升级包 + 回滚包；升级前跑契约测试与迁移检查。

---

## 7. 运行与运维

### 7.1 SLO

| 指标 | 目标 |
| --- | --- |
| API 可用性 | 99.9%（月） |
| 提交 p95 | < 300ms |
| 事件落库延迟 p95 | < 1s |
| worker 启动 p95 | < 8s（预热命中 < 2s） |
| 任务成功率（评测集） | ≥ 85% |
| 单任务成本 | 按领域基线，超基线 2 倍告警 |
| 审批响应 p95 | < 4h（业务 SLA，非系统） |
| 回滚时长 | < 5 分钟 |

### 7.2 可观测三件套

- **Trace**：`gateway → orchestrator → worker → DSH turn → tool/MCP → model` 一条链；
  传播 `traceparent`；采样策略按错误/慢请求加权。
- **Metrics**：run 成功率、P50/P95 时延、队列深度、worker 启动时长、审批等待、
  token/成本、缓存命中率、工具错误率（按工具/租户）。
- **Logs**：结构化；字段级脱敏；tenant/run/tool 可检索；审计日志与普通日志分开存。

告警分级：P0 全站不可用；P1 单租户不可用；P2 任务失败率升/成本异常；P3 容量预警。
每条告警必须有 runbook 链接，否则不许上线。

### 7.3 故障处置

| 故障 | 处置 |
| --- | --- |
| worker 崩溃 | 租约过期 → 重新排队 → 从 checkpoint/事件恢复 → 幂等键防重复副作用 |
| 队列积压 | KEDA 扩容；检查模型限流；必要时降级非关键租户 |
| 模型 429/5xx | Model Gateway 重试 + fallback 链；熔断；给用户可读原因 |
| 审批服务不可用 | 失败关闭；run 停在 waiting_approval；恢复后继续 |
| DB 主库故障 | 切主；事件写入重试；检查 seq 连续性 |
| 跨租户告警 | 立即停灰度；封禁路径；取证；修复网络/卷/RLS 策略 |
| 成本突增 | 按租户/工具归因；临时降预算；检查循环/压缩/缓存 |

### 7.4 成本运营

- **预算**：per-run / per-tenant 双上限；请求前预扣、请求后结算；超限熔断或降级。
- **缓存**：前缀缓存依赖稳定 system（DSH 已保证）；确定性任务可做结果缓存。
- **路由**：按任务类型选模型（规划/抽取/写作）；小模型优先；失败再升级。
- **上下文**：压缩、工具输出截断、图片卸载；别把整篇文档塞进 prompt。
- **单位经济**：每任务成本、每租户毛利、缓存命中率、平均轮次；每月复盘一次。

### 7.5 评测与发布门禁

没有评测集的生产 Harness 等于闭眼开车。最小可用：

1. **任务集**：20–50 个真实工单，每个带可执行验收（测试/命令/diff 约束/文件检查）。
2. **离线跑批**：通过率、平均轮次、平均 token、P95 时延。
3. **CI 门禁**：提示/工具/策略变更必须跑评测，低于基线不允许合并。
4. **线上**：金丝雀 + A/B，按租户或流量比例放量。
5. **事故集**：失败样本进回归集，每次修复加一条。

本仓库的 `labs/verify.py` 是最小形态（机制级断言）；生产要换成任务级评测。

---

## 8. 组织与交付

### 8.1 团队分工（RACI）

| 角色 | 人数 | 负责 | 关键交付 |
| --- | --- | --- | --- |
| 平台/控制面 | 2 | Gateway、Orchestrator、Session、K8s | 控制面 API 与稳定性 |
| Worker/DSH | 2 | 镜像、bundle、SDK 适配、升级 | worker 契约与版本升级 |
| 领域工具/知识 | 2 | MCP server、检索、产物模板 | 领域任务成功率 |
| 前端 | 1 | 工作台、审批、产物预览 | 可用性与交互 |
| SRE/QA | 1 | CI/CD、压测、混沌、安全 | SLO 与发布质量 |

决策：技术负责人对架构与版本节奏负责；领域负责人对任务质量负责；
安全/合规有一票否决权（尤其是数据边界与审批策略）。

### 8.2 架构治理

- **ADR**：每个关键决策一页（背景、选项、决定、代价、失效条件）。
- **RFC**：跨团队接口（事件 schema、worker 协议、审批回调）变更前先 RFC。
- **变更日历**：DSH 升级、模型切换、策略变更各有窗口；避开业务高峰。
- **评审委员会**：架构、平台、安全、领域各一人；只审「不可逆决策」，不审实现细节。
- **文档**：runbook、容量模型、故障复盘、升级记录；文档与代码同仓。

### 8.3 路线图

| 阶段 | 周期 | 交付 | 退出条件 |
| --- | --- | --- | --- |
| S0 验证 | 2 周 | 容器跑通 headless；领域 bundle；SDK 起停/取消/事件；审批桩；OTel | 5 项全过，否则降级自研 |
| S1 单租户 MVP | 8 周 | 控制面、队列、会话存储、容器 worker、3 个领域工具、20 条评测 | 内测 20 人，成功率 > 70% |
| S2 多租户 | 10 周 | 隔离、配额、计费、审批工作流、审计导出 | 跨租户越权 0，成本可归因 |
| S3 规模化 | 12 周 | 多副本、灰度、模型路由、缓存、私有化、SLO | P95 达标，单位成本下降 30% |

前 30 天：

| 周 | 事项 |
| --- | --- |
| W1 | S0-1/2：容器跑通 headless、写领域 bundle；确定场景与 3 个工具 |
| W2 | S0-3/4/5：sidecar、审批桩、OTel；Go/No-Go 评审 |
| W3 | 控制面骨架：DB 表、状态机、Gateway、SSE 转发 |
| W4 | worker 镜像 v0、领域 preset、第一条端到端任务、评测集初版 |

### 8.4 预算

| 项 | 估算 |
| --- | --- |
| 人力 | S0 0.3 人月、S1 8 人月、S2 10 人月、S3 12 人月 ≈ 30 人月 |
| 基础设施（500 并发） | 约 700 vCPU 峰值 + Postgres + 对象存储 + 可观测 |
| 模型成本 | 按任务基线 × 日活；缓存命中率每提升 10%，成本约降 6–8% |
| 工具/许可 | 镜像仓库、密钥管理、可观测、CI 分钟数 |

---

## 9. 风险与 Go/No-Go

| 风险 | 概率 | 影响 | 缓解 |
| --- | --- | --- | --- |
| DSH 仍是 rc，接口变更 | 高 | 高 | 锁版本；接触点收敛到 adapter；季度升级 + 契约测试 |
| 桌面/单机假设与 SaaS 冲突 | 中 | 高 | 进程外隔离；不把租户塞进 DSH |
| 沙箱不是容器级 | 高 | 高 | 外层容器 + 只读根 + 默认无网 + 白名单 |
| TS/Cordis 学习曲线 | 中 | 中 | 先做 S0 spike；bundle 只写领域层，不改内核 |
| 领域成功率不达标 | 中 | 高 | 缩场景、加人工复核、补知识库、换模型 |
| 成本失控 | 中 | 高 | 预算熔断、缓存、模型分级、上下文裁剪 |
| 团队规模不足 | 中 | 高 | < 3 人改选自研路线，把 DSH 当参考实现 |
| 供应链风险 | 低 | 中 | MIT 允许 fork；锁依赖 + SBOM + 私有镜像 + 签名 |

**Go/No-Go 十问**（任一为否就调整路线）：

1. 产品是「垂直领域 Agent 工作台」，而不是纯编码/纯编排吗？
2. 团队能在 2 周内跑通 S0 的五项 spike 吗？
3. 能接受每季度一次上游升级窗口吗？
4. 有容器/网络隔离的运维能力吗？
5. 多租户与计费是产品必需吗？（是 → 控制面自研）
6. 领域差异主要在「工具与流程」，而不是「循环本身」吗？
7. 能锁定 DSH 版本并维护 adapter 层吗？
8. 有 20 条以上可执行验收的领域任务吗？
9. 审批流能落到「人 + SLA + 留痕」，而不是弹窗点一下吗？
10. 出事故时，能在 5 分钟内回滚镜像与路由吗？

**什么时候不该用 DSH**：

- 团队 < 3 人且没有 TypeScript 经验——维护 adapter 与升级的成本会吃掉收益；
- 产品是纯确定性工作流（规则/表单/ETL），不需要自主循环——用工作流引擎更便宜；
- 合规要求「模型与运行时完全自研、不可用第三方」——那就只能自研，并接受成本；
- 只需要一个内部单用户助手——直接用 DSH Desktop/Web 即可，不必建平台。

---

## 10. 与本仓库其他文档的关系

| 你想深入 | 读这篇 |
| --- | --- |
| 为什么选 DSH、三条路线评分 | [14](14-harness-platform-selection.md) |
| 控制面/worker/事件契约的完整设计 | [15](15-option-c-technical-design.md) |
| 里程碑、团队、测试、预算 | [16](16-implementation-plan.md) |
| 容器化与安全默认 | [19](19-s0-container.md) |
| OTLP span 树与 collector | [20](20-otel.md) |
| 鉴权、租户、配额、双人审批 | [21](21-s2-auth-tenancy.md)、[23](23-s2-full.md) |
| CI/CD 与镜像发布 | [22](22-ci.md) |
| 对象存储与预签名下载 | [24](24-s3-artifacts.md) |
| 生产 Harness 的一般原则 | [11](11-production-harness.md) |
| 安全、组织落地、心智模型 | [09](09-security-and-org.md) |

本仓库已经有的可运行验证件：

- `spike/dsh-bundle/`：领域 bundle（MCP 工具 + 两档权限预设），三层校验通过；
- `spike/dsh-worker/`：HTTP ↔ DSH SDK 适配骨架，SSE/审批/取消/幂等，6 项测试；
- `deploy/s0-container/`：容器镜像与验证矩阵（非 root、只读根、禁网白名单）；
- `observability/` + `deploy/otel/`：OTLP 追踪与 collector；
- `docs/15` 的 API/事件/表结构可以直接作为控制面起点。

---

## 11. 自测

1. 为什么「每 run 一个容器」而不是「一个 worker 跑多个租户的 run」？如果改成后者，
   哪三条不变量会先被破坏？
2. 控制面为什么必须单写事件？worker 直接写库会带来哪些一致性问题？
3. DSH 的 sandbox 与平台的容器隔离各自防什么？只做一层会漏什么？
4. SDK 没有 cancel RPC，这对状态机、超时、资源回收集合有什么设计要求？
5. 如果 DSH 下个版本改了事件形状，你的哪一层需要改？为什么只改那一层？
6. 你的领域任务集有多少条？没有它，S1 的「成功率 ≥ 70%」凭什么验收？
7. 私有化与 SaaS 共用一套镜像时，哪些差异必须外置到配置？哪些绝不能外置？
8. 如果老板要求「三个月全量上线多租户」，你会砍掉哪些范围？先保哪三条不变量？
