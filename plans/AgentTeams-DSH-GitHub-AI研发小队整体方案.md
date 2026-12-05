# AgentTeams + DeepSeek Harness + GitHub

## 打造 AI 研发小队：整体方案

> **版本**：v1.0（2026-12-04）
> **适用基线**：AgentTeams v1.2.9；DeepSeek Harness Worker runtime（固定 `@deepseek-ai/dsh@0.1.1-rc.2` 兼容线）；GitHub Cloud 或 GitHub Enterprise
> **配套清单**：`plans/agentteams-dsh-squad.yaml`（7 个 DSH Worker + 1 个 Team + 1 个 L2 Human）
> **一句话**：AgentTeams 负责“组织与治理”，DeepSeek Harness 负责“统一执行”，GitHub 负责“交付与审计”；人类保留合并与发布权。

---

## 0. 一页纸

### 0.1 方案是什么

把 AI 研发小队做成一条可审计的交付流水线，而不是一群会聊天的 Agent：

```text
GitHub Issue
   │
   ▼
Manager（DSH）── 只编排，不写代码
   │  Leader Room
   ▼
Team Leader（DSH）── 拆解、排依赖、验收、返工
   │  Team Room
   ├── Issue Analyst（DSH）── 复现、澄清、写 spec / acceptance
   ├── Backend Dev（DSH）──── 实现、单测、Draft PR
   ├── Frontend Dev（DSH）─── 实现、单测、Draft PR
   ├── QA Engineer（DSH）──── 对 PR 指定 SHA 独立验收
   ├── Code Reviewer（DSH）── 只读评审，不改代码
   └── Release Engineer（DSH）─ 版本/Changelog/发布 PR
   │
   ▼
GitHub Draft PR + CI + 证据
   │
   ▼
Human Tech Lead：Review → Merge → Release
```

### 0.2 一张架构图

```mermaid
flowchart TB
  H["Human / Tech Lead<br/>Dashboard · Matrix"] --> M["Manager（DSH）<br/>只编排 · 不写代码"]
  M -->|"Leader Room"| L["Team Leader（DSH）<br/>交付负责人"]
  L -->|"Team Room"| A["Issue Analyst（DSH）"]
  L --> B["Backend Dev（DSH）"]
  L --> F["Frontend Dev（DSH）"]
  L --> Q["QA Engineer（DSH）"]
  L --> R["Code Reviewer（DSH）"]
  L --> P["Release Engineer（DSH）"]

  subgraph PLATFORM["AgentTeams 平台"]
    MX["Tuwunel / Matrix<br/>房间与过程可见"]
    MI["MinIO<br/>共享任务目录"]
    HG["Higress AI Gateway<br/>模型 / MCP / 凭证"]
    CT["Controller + CRD<br/>生命周期与权限"]
  end

  A --> MI
  B --> MI
  F --> MI
  Q --> MI
  R --> MI
  P --> MI
  A --> HG
  B --> HG
  F --> HG
  Q --> HG
  R --> HG
  P --> HG
  HG -->|"模型调用"| DS["DeepSeek API"]
  HG -->|"GitHub MCP"| GH["GitHub"]
  GH --> REPO["Repo · Issues · PR · Actions"]
  H -->|"Review / Merge"| REPO
```

### 0.3 编制与节奏

| 阶段 | 时间 | 编制 | 目标 |
|---|---|---|---|
| Phase 0 | 第 1 周 | 平台工程师 + Tech Lead | 跑通 DSH 全链路、仓库门禁、模型网关 |
| Phase 1 | 第 2–3 周 | 4 个 Agent：Leader / Analyst / Dev / QA | 10–15 个真实 Issue，Draft PR 交付 |
| Phase 2 | 第 4–5 周 | 7 个 Agent：拆分前后端，加 Reviewer / Release | 20+ Issue，独立测试与评审闭环 |
| Phase 3 | 第 6–7 周 | 同上 + K8s / 观测 / 安全 | 生产化，SLO、告警、Runbook |
| Phase 4 | 第 8 周 | 复制到第二个仓库/团队 | 规模化与复盘 |

### 0.4 三条红线

1. **AI 不合并、不发布**：所有合并、生产发布、密钥操作必须由人类在 GitHub / 发布系统中批准。
2. **Worker 不持有真实凭证**：模型 Key、GitHub PAT / App 私钥只存在 Higress 或凭证服务中，Worker 只拿短期消费者令牌。
3. **测试与评审必须独立**：QA 不对自己参与实现的 PR 做最终验收；Reviewer 只读，不改代码；人类对合并负责。

### 0.5 成功标准（试点结束）

| 指标 | 目标 |
|---|---|
| Issue → Draft PR 的中位 Lead Time | ≤ 2 个工作日（S/M 规模） |
| 首次 QA 通过率 | ≥ 60%（Phase 1），≥ 75%（Phase 2） |
| 合并后逃逸缺陷 | < 5% |
| 每个任务人工干预次数 | ≤ 1.5 次 |
| CI 首轮通过率 | ≥ 80% |
| 每个已合并 PR 的模型成本 | 可核算、可归因、在预算内 |
| DSH 会话恢复成功率 | ≥ 95%（重启/中断演练） |

---

## 1. 为什么是这三个

### 1.1 三者分工

| 层 | 角色 | 负责 | 不负责 |
|---|---|---|---|
| **AgentTeams** | 组织与治理控制面 | Manager / Team / Worker 生命周期、Matrix 房间、任务分派、审批、共享文件、网关、Trace、权限 | 不提供模型能力；不替代 GitHub；不替人类做合并决策 |
| **DeepSeek Harness** | 统一 Agent 执行器 | 单 Agent 的推理、工具调用、代码编辑、命令执行、Matrix 房间续聊、文件往返、重启恢复 | 不负责团队编制；不负责跨 Agent 任务编排；不持有真实凭证 |
| **GitHub** | 交付与审计系统 | Issue、分支、PR、Review、Actions、分支保护、CODEOWNERS、审计日志 | 不负责 Agent 编排；不负责模型推理 |
| **Higress** | 凭证与流量网关 | 模型路由、MCP 路由、消费者令牌、真实 Key 托管、限流 | 不做业务判断 |
| **MinIO** | 共享文件系统 | 任务目录、产物、日志、跨 Worker 交接 | 不做权限决策 |

### 1.2 组合的价值

1. **组织边界清晰**：Manager 只通过 Leader Room 与 Leader 沟通，不穿透 Team；Team Room 不含 Manager。这使“谁负责交付”在平台层就是确定的，而不是靠提示词约束。
2. **执行器统一**：DSH 的 Manager、Team Leader、Worker 使用同一镜像，角色由 CRD 声明决定。供应链、升级、排障、观测都只需维护一套运行时。
3. **过程可见**：每个 Agent 在 Matrix 房间中工作，人类可以随时插入、补充要求、停止；不是黑盒批处理。
4. **凭证不落地**：Worker 只持消费者令牌，真实模型 Key / GitHub 凭证在网关侧。即使某个 Worker 被提示词注入攻破，也拿不到长期凭证。
5. **交付可审计**：所有代码变更落到 GitHub PR，CI、Review、审批、合并、发布都有记录；AgentTeams 的 Trace 负责“过程”，GitHub 负责“结果”。

### 1.3 不适用场景

- 没有明确验收标准的探索性研究、开放式架构设计。
- 需要人类实时面对面决策、频繁变更方向的任务。
- 强合规要求但尚未完成数据出境 / 模型供应商评估的场景。
- 期望“全自动合并到 main、全自动发布生产”的场景——本方案明确不支持。
- 单次几十万行的大规模迁移；应拆成可验收的小任务，或先用传统工程手段。

### 1.4 版本基线

| 组件 | 基线 | 说明 |
|---|---|---|
| AgentTeams | v1.2.9 | 含一键研发小队、任务状态机、Steer、统一审批、多运行时、Trace、内存优化 |
| Dashboard | v1.4.4 | 与 v1.2.9 配套 |
| DSH runtime | `agentteams-harness-deepseek`，固定 `@deepseek-ai/dsh@0.1.1-rc.2` | 上游 README 明确这是实验性 harness，但已支持 Manager / Worker / Team Leader |
| DSH 镜像 | `worker.defaultImage.deepseekHarness` 对应镜像 | 生产必须 pin tag 或 digest，不使用 `latest` |
| GitHub | Cloud / Enterprise | 需要分支保护、Actions、CODEOWNERS、GitHub App 或细粒度 PAT |

**版本差异提示**：v1.2.9 Release 称 DSH 已纳入正式发布，但同版本 README / K8s 文档仍标“实验性 headless Harness”。本方案按“可生产试点、但需 pin 版本与灰度”处理，不把 DSH 当成无风险组件。

**与前一版方案的关系**：本方案保留前一版的角色边界、任务契约、G0–G7 门禁与人工合并/发布原则，只把运行时从“QwenPaw/Codex 混编”收敛为“全 DSH”。如果 DSH 在目标版本出现阻塞，可先把 Manager 回退到 QwenPaw，Team 侧仍保持 DSH；不建议整体退回多运行时，除非 DSH 的阻塞无法在 1 周内解决。

### 1.5 必须知道的 DSH 边界

这些不是“注意事项”，而是会直接影响方案设计的硬约束：

| 边界 | 影响 | 设计对策 |
|---|---|---|
| DSH 启动时**拒绝 Matrix E2EE** | 不能把 DSH 放进加密房间 | 部署层关闭 E2EE；用 TLS、私网、SSO、房间成员控制补偿 |
| 原生输出预算默认 **16,384 tokens** | 大代码块 / 长报告可能被截断 | 用文件产物而非聊天长文；按模型调 `AGENTTEAMS_MODEL_MAX_TOKENS`；任务拆小 |
| 输出截断会被报告为**失败**，不会当成成功提交 | 任务可能“看起来完成但实际截断” | 验收必须检查 `result.md` 与产物完整性；不要只看房间消息 |
| 任务轮次**没有隐式 1 小时上限** | 可能长时间占用资源 | 显式设置 `AGENTTEAMS_DSH_TASK_TIMEOUT_SECONDS` 与平台任务超时 |
| 已分配任务可在保存的 native session 中**再续一次** | 重试语义不是无限重试 | 写操作必须幂等；未知写入会被 fence；验收确认“已确认结果” |
| 审批决定绑定**原始人类、房间、请求** | 不能由其他 Agent 代批 | 审批卡只给授权人类；Agent 不得代替人类点击 |
| Manager / Leader / Worker **同镜像** | 不能靠镜像区分角色 | 角色由 CRD 的 `identity` / `soul` / `agents` / `skills` 声明 |
| DSH 是 headless harness | 没有图形界面 | 通过 Matrix / Dashboard 交互；不要假设有浏览器 UI |

---

## 2. 目标与原则

### 2.1 目标

**业务目标**：让 AI 小队稳定承担“仓库 Issue → 可评审 Draft PR”的交付，缩短 Lead Time，同时不降低合并质量。

**技术目标**：

- 一套 DSH 镜像覆盖 Manager / Leader / Worker，减少运行时碎片。
- 一条凭证链：Worker → Higress → 模型 / GitHub，Worker 无长期密钥。
- 一套任务契约：每个任务有 spec、acceptance、progress、result、证据。
- 一套门禁：CI、独立 QA、独立 Review、人类合并/发布。
- 一套观测：Task Trace + GitHub Actions + 成本归因。

**非目标**：

- 不追求无人值守的全自动研发。
- 不在首期引入产品经理、UI 设计、数据分析等角色。
- 不把多个仓库塞进一个 Team。
- 不用 Agent 替代架构评审、技术选型、生产变更审批。

### 2.2 六条原则

1. **Artifact-first**：房间消息不是交付物；`shared/tasks/<task-id>/` 下的文件才是。
2. **独立验证**：实现者不给自己做最终验收；QA 与 Reviewer 不共享同一上下文偏见。
3. **最小权限**：每个角色只拿完成本任务所需的工具与分支权限。
4. **人类门禁**：合并、发布、密钥、生产变更必须人类批准。
5. **单一事实源**：任务状态以 AgentTeams 为准，代码状态以 GitHub 为准，过程证据以任务目录为准。
6. **先度量再扩编**：Phase 1 的指标不达标，不进入 7 角色；单 Team 不稳定，不复制第二个 Team。

---

## 3. 总体架构

### 3.1 逻辑架构

```mermaid
flowchart LR
  subgraph HUMAN["人类层"]
    ADM["平台 Admin"]
    TL["Tech Lead / Reviewer"]
    RM["研发经理（L2）"]
  end

  subgraph ORG["AgentTeams 组织层"]
    MGR["Manager（DSH）"]
    LEAD["Team Leader（DSH）"]
    W1["Issue Analyst"]
    W2["Backend Dev"]
    W3["Frontend Dev"]
    W4["QA Engineer"]
    W5["Code Reviewer"]
    W6["Release Engineer"]
  end

  subgraph EXEC["执行与凭证层"]
    HG["Higress Gateway"]
    MI["MinIO Shared FS"]
    MX["Matrix / Tuwunel"]
  end

  subgraph DELIVERY["交付层"]
    GH["GitHub"]
    CI["Actions / Checks"]
    PR["Draft PR"]
  end

  ADM --> MGR
  RM --> LEAD
  TL --> GH
  MGR --> LEAD
  LEAD --> W1
  LEAD --> W2
  LEAD --> W3
  LEAD --> W4
  LEAD --> W5
  LEAD --> W6
  W1 --> MI
  W2 --> MI
  W3 --> MI
  W4 --> MI
  W5 --> MI
  W6 --> MI
  W1 --> HG
  W2 --> HG
  W3 --> HG
  W4 --> HG
  W5 --> HG
  W6 --> HG
  HG --> GH
  GH --> CI
  GH --> PR
```

### 3.2 请求与委派路径

```text
Human → Manager（目标 / 优先级 / 预算）
Manager → Team Leader（创建任务、传目标与验收标准）
Team Leader → Worker（拆解、依赖、输入、产物路径）
Worker → Team Leader（提交结果 / 异常 / 阻塞）
Team Leader → Manager（阶段汇总 / 需要决策）
Manager → Human（待审批 / 待合并 / 需要业务决策）
```

硬规则：

- Manager **不直接**给 Team Worker 派活；只通过 Leader。
- Team Leader **不写业务代码**；只做拆解、协调、验收、返工。
- Worker **只在自己的 Team 内**工作；一个 Worker 只能属于一个 Team。
- 需要跨团队协作时，由 Manager 建第二个 Team，或把共享依赖上升为平台任务；不要让 Worker 私自拉群。

### 3.3 部署形态

| 形态 | 适用 | 组件 | 说明 |
|---|---|---|---|
| 本地 Docker | Phase 0–1 试点 | 单容器 Controller（内置 Higress/Tuwunel/MinIO/Element）+ 独立 Manager/Worker 容器 | 最低 2C4G，建议 4C8G；官方安装包不支持 Windows 虚拟机场景 |
| Kubernetes | Phase 3+ 生产 | Controller、Manager、Worker、Tuwunel、MinIO、Higress、Element 独立工作负载 | K8s 1.24+、Helm 3.7+；建议 3 节点 8C16G 起 |
| 混合 | 过渡 | 本地 Manager + K8s Worker | 不推荐长期使用；网络与凭证链复杂 |

### 3.4 数据与产物流

```text
GitHub Issue
  → AgentTeams Task（task-id）
  → MinIO: teams/dev-squad/shared/tasks/<task-id>/
       spec.md / acceptance.md / plan.md
       progress/YYYY-MM-DD.md
       artifacts/
       test-report.md / review.md / result.md
  → GitHub branch ai/<task-id>-<slug>
  → Draft PR（链接 issue + task-id）
  → CI checks + QA report + Review
  → Human merge
  → Release PR / tag
```

原则：**聊天传意图，文件传产物，Git 传代码**。不要把大段代码、日志、测试输出塞进 Matrix 消息；消息只放路径、commit SHA、PR URL、结论。

### 3.5 关键设计决策

| 决策 | 选择 | 理由 | 替代方案 |
|---|---|---|---|
| Manager 运行时 | DSH（目标态） | 全栈统一镜像、统一 Trace、统一升级 | QwenPaw 作为回退：DSH Manager 在目标版本不可用时 |
| Team 运行时 | 全部 DSH | Leader/Worker 同镜像，角色靠 CRD | 混编 QwenPaw/Codex 会增加供应链与行为差异 |
| 代码交付 | Draft PR，人类合并 | 可审计、可回滚、保留人工责任 | 直接 push main：禁止 |
| GitHub 接入 | GitHub MCP + 网关凭证 | Worker 不持 PAT；工具调用可审计 | Worker 内 `gh` CLI：凭证会落地，不推荐 |
| 测试 | QA 独立验收 + CI | 实现者不自验；CI 提供可复现证据 | 只靠开发自测：缺陷逃逸高 |
| Team 粒度 | 一 Team 一仓库/领域 | 权限、上下文、指标清晰 | 一 Team 多仓库：权限与上下文污染 |
| 部署 | 先本地后 K8s | 快速验证，再补生产属性 | 直接上 K8s：试错成本高 |

---

## 4. 组织设计

### 4.1 编制演进

```text
Phase 1（4 Agent）                 Phase 2（7 Agent）
─────────────────                 ─────────────────
Team Leader                       Team Leader
Issue Analyst                     Issue Analyst
Full-stack Dev          ──拆分──▶  Backend Dev
                                  Frontend Dev
QA Engineer                       QA Engineer
（人类 Tech Lead 兼 Review） ──▶   Code Reviewer
（人类 Release Manager）    ──▶   Release Engineer
```

不要一上来建 20 个 Agent。每增加一个角色，都要有明确的输入/输出/权限和不重叠的职责，否则只会增加协调成本。

### 4.2 Phase 1：4 个 Agent 的最小闭环

| 角色 | 一句话职责 | 主要输入 | 主要输出 | 写权限 |
|---|---|---|---|---|
| **Team Leader** | 把 Issue 变成可执行任务图，并对交付负责 | Issue、仓库上下文、验收标准 | `plan.md`、任务分派、`result.md` 汇总 | 不写代码；可写任务目录 |
| **Issue Analyst** | 把模糊需求变成可测试的 spec | Issue、代码、历史 PR | `spec.md`、`acceptance.md`、风险清单 | 只读代码；可写任务目录 |
| **Full-stack Dev** | 实现并提交 Draft PR | spec、acceptance、仓库约定 | 代码、单测、Draft PR、自检记录 | 可写 `ai/**` 分支 |
| **QA Engineer** | 对 PR 指定 SHA 做独立验收 | PR、acceptance、CI 结果 | `test-report.md`、缺陷/复现步骤 | 只读产品代码；可写测试分支/报告 |

Phase 1 的 Dev 由 `backend-dev` 兼任全栈（YAML 中暂不启用 `frontend-dev`）；Phase 2 再拆分前后端。Phase 1 的 Review 由人类 Tech Lead 承担；Release 由人类 Release Manager 承担。这样可以在不增加 Agent 的情况下先验证“实现 + 独立测试”是否成立。

### 4.3 Phase 2：7 个 Agent 的完整编制

| 角色 | 职责 | 关键产物 | 禁止事项 |
|---|---|---|---|
| **Team Leader** | 拆解、排依赖、分派、验收、返工、汇总 | `plan.md`、任务状态、`result.md` | 不写业务代码；不绕过人类审批 |
| **Issue Analyst** | 复现、澄清、影响分析、验收标准 | `spec.md`、`acceptance.md` | 不改产品代码；不替 Leader 做排期 |
| **Backend Dev** | 服务端/API/数据/集成实现 | 代码、单测、迁移、Draft PR | 不改前端；不合并；不碰生产配置 |
| **Frontend Dev** | UI/交互/前端测试 | 代码、组件测试、截图、Draft PR | 不改后端契约；不合并 |
| **QA Engineer** | 测试设计、独立验收、回归 | `test-report.md`、缺陷、证据 | 不修产品代码；不给自己实现的 PR 验收 |
| **Code Reviewer** | 只读评审：正确性、可维护性、安全、测试 | `review.md`、评论、结论 | 不提交代码；不代替人类批准 |
| **Release Engineer** | 版本号、Changelog、发布 PR、发布检查 | Release PR、发布清单 | 不打 tag、不发布生产；仅限发布相关文件 |

### 4.4 角色卡

#### Team Leader

- **目标**：让每个任务都有唯一负责人、明确输入、可验收输出。
- **必须先做**：读 Issue 与仓库约定；确认 `acceptance.md`；画任务图（节点、依赖、负责人）；给每个节点分配独立任务目录。
- **验收时**：对照 acceptance 逐条勾；检查 commit SHA、CI、测试报告、Review 结论；不通过就返工，不“口头通过”。
- **升级条件**：需求冲突、范围蔓延、跨仓库依赖、预算超限、连续两次返工。
- **提示词要点**：你是交付负责人，不是实现者；你只通过任务和产物管理，不直接改代码；任何“完成”必须有证据路径。

#### Issue Analyst

- **目标**：把 Issue 变成开发可以直接执行、QA 可以直接验收的 spec。
- **必须输出**：问题复现步骤、影响范围、非目标、验收标准（可测试）、风险与回滚。
- **只读边界**：可以读代码、跑只读命令、查历史 PR；不得修改产品代码。
- **升级条件**：需求不可测试、缺少业务决策、涉及合规/隐私。

#### Backend / Frontend Dev

- **目标**：用最小变更实现 acceptance，并提交可评审的 Draft PR。
- **必须输出**：代码、单测、必要的迁移/配置说明、自检命令与结果、PR 链接。
- **分支规则**：只写 `ai/<task-id>-<slug>`；不写 `main`；不 force push 已评审的提交。
- **升级条件**：契约不清、需要改公共 API、需要新增依赖、测试环境不可用。

#### QA Engineer

- **目标**：独立判断 PR 是否满足 acceptance，而不是重复开发的自测。
- **必须输出**：测试环境、测试数据、执行命令、实际结果、失败复现、结论。
- **独立性**：验收对象是 PR 的**指定 commit SHA**；不得在验收过程中修改产品代码；发现缺陷只报告，不顺手修。
- **升级条件**：环境不可复现、缺陷跨团队、验收标准自相矛盾。

#### Code Reviewer

- **目标**：在人类合并前，找出正确性、可维护性、安全、测试缺口。
- **只读**：只评论、给结论；不提交代码、不改分支。
- **结论**：`approve` / `request changes` / `comment`；必须引用文件与行号，必须说明“为什么”。
- **升级条件**：架构级变更、安全敏感变更、公共契约变更。

#### Release Engineer

- **目标**：把已合并变更整理成可发布的版本，不负责“决定是否发布”。
- **允许写**：版本号、Changelog、发布配置、Release PR；不直接打 tag、不直接发布生产。
- **人类门禁**：Release PR 由人类批准；生产发布由人类在发布系统执行。

### 4.5 RACI

> R = 执行，A = 最终负责，C = 被咨询，I = 被通知。

| 活动 | Manager | Leader | Analyst | Dev | QA | Reviewer | Release | Human |
|---|---|---|---|---|---|---|---|---|
| Issue 接收与优先级 | A | R | C | I | I | I | I | C |
| 需求澄清 / spec | I | A | R | C | C | I | I | C |
| 任务拆解与排依赖 | I | A/R | C | C | C | I | I | I |
| 实现 | I | A | C | R | I | I | I | I |
| 单测 / 自检 | I | A | I | R | C | I | I | I |
| 独立验收 | I | A | C | I | R | C | I | I |
| 代码评审 | I | A | I | C | C | R | I | C |
| 合并 | I | C | I | I | I | C | I | A/R |
| 发布 | I | C | I | I | I | I | R | A |
| 生产事故复盘 | I | A | C | C | C | C | C | R |

### 4.6 人类角色与权限

| 人类角色 | AgentTeams 权限 | GitHub 权限 | 职责 |
|---|---|---|---|
| 平台 Admin | L1 / Admin | Org Owner 或 Repo Admin | 安装、升级、模型/网关、审计 |
| 研发经理 | L2，绑定 `dev-squad` | Repo Maintain（可不合并） | 业务优先级、验收、预算 |
| Tech Lead | L1 或 L2 | Repo Maintain / Admin | 架构决策、最终 Review、合并 |
| 安全 / 合规 | L2 只读或 L3 | Security Manager | 凭证、数据、供应链审查 |
| 发布经理 | L2 | Environment Admin | 生产发布审批 |

L2 只能修改本团队 Worker 的 `skills` 字段，不能改模型、镜像、资源；L3 只能与指定 Worker 对话。权限设计要让“能对话”和“能改配置”分离。

### 4.7 多团队扩展

| 模式 | 适用 | 规则 |
|---|---|---|
| 单 Team 全职能 | 一个仓库、一个产品域 | 默认；先跑稳 |
| 按产品域分 Team | 多仓库/多产品 | 一 Team 一仓库/领域；Manager 通过各自 Leader 协调 |
| 按职能分 Team | 不推荐 | 跨 Team 依赖会爆炸；除非有平台团队支撑 |

扩展规则：

- 新 Team 必须有独立仓库或独立领域边界，不能只是“人多”。
- 平台型角色（Release、Security、Platform）做成独立 Worker，由 Manager 直接调度，不塞进每个 Team。
- 每个 Team 的共享目录、指标、Runbook 独立；不要共用任务目录。
- 连续 4 周指标稳定，再复制下一个 Team。

---

## 5. 端到端流程

### 5.1 状态机

```mermaid
stateDiagram-v2
  [*] --> G0
  state "G0 接单" as G0
  state "G1 需求分析" as G1
  state "G2 方案与契约" as G2
  state "G3 实现" as G3
  state "G4 独立测试" as G4
  state "G5 评审" as G5
  state "G6 人类合并" as G6
  state "G7 发布" as G7

  G0 --> G1: 验收标准初稿
  G1 --> G2: spec/acceptance 通过
  G2 --> G3: 契约与任务图确认
  G3 --> G4: Draft PR + CI
  G4 --> G5: 测试报告通过
  G5 --> G6: Review approve + CI 绿
  G6 --> G7: 人类合并
  G7 --> [*]: 人类发布

  G1 --> G0: 需求不清
  G2 --> G1: 方案不成立
  G3 --> G3: 返工
  G4 --> G3: 缺陷/验收失败
  G5 --> G3: 要求修改
  G6 --> G3: 合并前冲突
```

### 5.2 G0–G7 门禁

| 门禁 | 负责人 | 输入 | 必须产出 | 通过条件 | 失败动作 |
|---|---|---|---|---|---|
| **G0 接单** | Manager | Issue / 人类目标 | 任务 ID、优先级、预算、仓库 | 目标可陈述、仓库可访问 | 退回人类澄清 |
| **G1 需求分析** | Analyst | Issue、代码、历史 | `spec.md`、`acceptance.md`、风险 | 验收标准可测试、范围/非目标明确 | 退回 G0 或升级人类 |
| **G2 方案与契约** | Leader + Dev | spec、仓库约定 | `plan.md`、接口契约、任务图 | 依赖清晰、每个节点有负责人/产物 | 重拆或升级架构评审 |
| **G3 实现** | Dev | plan、契约 | 代码、单测、Draft PR、自检 | 本地/CI 通过、PR 链接 issue | 返工 |
| **G4 独立测试** | QA | PR SHA、acceptance、CI | `test-report.md`、缺陷 | 指定 SHA 上验收通过、证据可复现 | 返工或标记阻塞 |
| **G5 评审** | Reviewer | PR、test-report | `review.md`、评论 | 无 blocking 问题、测试充分 | request changes |
| **G6 人类合并** | Human | PR、全部证据 | Merge commit | 分支保护满足、人类批准 | 关闭/返工 |
| **G7 发布** | Release + Human | 已合并变更 | Release PR、Changelog、tag（人类） | 发布清单完成、人类批准 | 回滚/延期 |

### 5.3 任务生命周期与 DSH 会话

AgentTeams 的任务状态以平台为准（`pending → assigned → accepted → running → submitted → approved / rework / blocked / cancelled`，实际名称以版本为准）。DSH 侧的关键机制：

1. **一个 Matrix 房间一个 DSH session**：任务房间隔离上下文，避免不同任务互相污染。
2. **续聊**：同一房间内的补充要求进入同一 session；适合“实现 → 根据 Review 修改”的连续工作。
3. **保存与恢复**：DSH 保存 room-to-session 映射和有界事件历史；重启后按房间恢复。
4. **再续一次**：已分配任务可在保存的 native session 中再续一次，但要求所有已记录操作都有确认结果；未知写入会被 fence。
5. **完成判定**：以 `result.md` + 产物 + 证据为准，不以房间里的“我做完了”为准。

任务目录建议：

```text
shared/tasks/<task-id>/
├── spec.md                 # 需求、范围、非目标、风险
├── acceptance.md           # 可测试的验收标准（AC-1..N）
├── plan.md                 # 任务图、依赖、负责人、时间盒
├── progress/
│   └── 2026-12-04.md       # 当日进展、阻塞、下一步
├── artifacts/              # 日志、截图、生成的报告、benchmark
├── test-report.md          # QA 独立验收
├── review.md               # Reviewer 结论
└── result.md               # 最终交付说明 + 证据索引
```

### 5.4 返工、阻塞、变更

| 情形 | 判定 | 动作 | 记录 |
|---|---|---|---|
| QA 失败 | acceptance 未满足 | 创建返工任务，附失败用例与 SHA | `test-report.md` + 新 commit |
| Review request changes | 代码质量/设计问题 | 原任务返工，不新建重复任务 | `review.md` + 评论链接 |
| 需求变更 | 范围/验收变化 | Leader 暂停任务，更新 spec/acceptance，重新确认 | `spec.md` 版本 + 变更原因 |
| 环境阻塞 | CI/依赖/权限不可用 | 标记 blocked，升级 Manager/人类 | `progress` + 阻塞 owner |
| 连续两次返工 | 任务定义或能力问题 | Leader 重拆或换人；必要时人类介入 | 复盘记录 |
| 超预算 | token/时间超限 | 停止并升级，不静默续跑 | 成本记录 |

返工必须保留**产物版本**与**审核原因**；不要覆盖旧报告。Git 用新 commit，不 force push 已评审分支。

### 5.5 并行策略

```text
G1 需求分析
  ├── Analyst 写 spec/acceptance
  └── QA 提前写测试设计（不执行）
        │
G2 契约确认
  ├── Backend Dev 实现 API
  ├── Frontend Dev 按契约实现
  └── QA 准备测试数据/环境
        │
G3 实现（并行）
  ├── Backend PR
  └── Frontend PR
        │
G4 独立测试（按 PR 分别验收）
        │
G5 评审（可并行，但合并按依赖顺序）
```

原则：**先契约、后并行**。没有接口契约就并行前后端，返工率会显著上升。

### 5.6 时序示例

```mermaid
sequenceDiagram
  participant H as Human
  participant M as Manager
  participant L as Leader
  participant D as Dev
  participant Q as QA
  participant R as Reviewer
  participant G as GitHub

  H->>M: Issue #123 + 优先级
  M->>L: 创建任务，附验收标准
  L->>L: 拆解、排依赖、建任务目录
  L->>D: 实现任务（spec/acceptance/路径）
  D->>G: 创建 ai/t-123-... 分支
  D->>G: Draft PR + CI
  D-->>L: 提交 commit SHA / PR / 自检
  L->>Q: 独立验收（指定 SHA）
  Q->>G: 读取 PR/CI/测试环境
  Q-->>L: test-report.md
  alt 验收通过
    L->>R: 评审
    R-->>L: review.md（approve）
    L->>M: 汇总证据
    M->>H: 待合并
    H->>G: Merge
  else 验收失败
    L->>D: 返工（失败用例 + SHA）
  end
```

---

## 6. 工程契约

### 6.1 任务目录

任务目录是跨 Agent 的唯一交接面。要求：

- 每个任务一个目录，路径在委派消息中给**完整路径**。
- 每个责任一个独立 `result` 文件，不共用。
- 进度日志按天追加，不覆盖历史。
- 产物用文件，不用聊天长文；消息只放路径/摘要。
- 任务结束后目录只读保留，供复盘与审计。

### 6.2 模板

**spec.md**

```markdown
# Spec: <task-id> <title>

## 背景
## 问题 / 复现步骤
## 目标
## 非目标
## 影响范围
## 约束（兼容性/性能/安全）
## 风险与回滚
## 开放问题
```

**acceptance.md**

```markdown
# Acceptance: <task-id>

- AC-1: <可测试的陈述>
  - 验证方式:
  - 证据:
- AC-2: ...
- 回归范围:
- 不验收项:
```

**result.md**

```markdown
# Result: <task-id>

## 结论
## 变更摘要
## 证据
- commit SHA:
- PR:
- CI run:
- test-report:
- review:
## 未完成 / 已知问题
## 后续建议
```

### 6.3 Git / PR 规范

| 项 | 规范 |
|---|---|
| 分支 | `ai/<task-id>-<slug>`，例如 `ai/t-123-fix-login-timeout` |
| 提交 | Conventional Commits；一个提交一件事；不混格式化 |
| PR | Draft 起步；标题 `[AI] <type>(<scope>): <summary>` |
| 关联 | PR 描述必须链接 Issue 与 task-id |
| 大小 | 目标 ≤ 400 行有效 diff；超过则拆分 |
| 变更 | 不 force push 已评审提交；用新 commit 响应 Review |
| 合并 | Squash merge；人类执行；不 auto-merge |
| 分支保护 | `main` 禁止直接 push；要求 PR、Review、CI、线性历史 |

### 6.4 证据规范

每个“完成”的声明必须附：

- 变更的 commit SHA（不是“最新代码”）。
- PR URL 与 CI run URL。
- 执行过的命令与结果摘要（不是“测试通过”四个字）。
- 失败/边界用例的实际输出。
- 截图/日志放在 `artifacts/`，不贴密钥、令牌、用户数据。
- QA 报告必须写明测试的**具体 SHA**；Review 必须引用文件与行号。

### 6.5 DoR / DoD

**Definition of Ready（进入实现前）**

- [ ] Issue 有明确目标、范围、非目标。
- [ ] acceptance 至少 3 条可测试标准。
- [ ] 依赖、接口契约、测试环境明确。
- [ ] 仓库权限、分支、CI 可用。
- [ ] 任务目录、负责人、时间盒已分配。

**Definition of Done（进入合并前）**

- [ ] acceptance 全部通过，证据可复现。
- [ ] 单测/集成/静态检查通过。
- [ ] QA 在指定 SHA 上独立验收通过。
- [ ] Reviewer approve，无 blocking 评论。
- [ ] 无密钥/敏感数据；无调试残留。
- [ ] PR 描述完整，回滚方案明确。
- [ ] 人类批准合并。

### 6.6 PR 模板

```markdown
## 关联
- Issue: #
- Task: <task-id>

## 变更
## 验收
- [ ] AC-1
- [ ] AC-2

## 证据
- commit:
- CI:
- test-report:
- review:

## 风险 / 回滚
## 未完成
```

---

## 7. DeepSeek Harness 运行时设计

### 7.1 运行时矩阵

| 角色 | runtime | 模型类型 | 说明 |
|---|---|---|---|
| Manager | `deepseek-harness` | 推理型 | 目标态全 DSH；若目标版本 Manager 不支持，回退 QwenPaw |
| Team Leader | `deepseek-harness` | 推理型 | 拆解/验收/协调，不写代码 |
| Issue Analyst | `deepseek-harness` | 推理型 | 需求分析、验收标准 |
| Backend Dev | `deepseek-harness` | 编码型 | 代码编辑、命令、测试 |
| Frontend Dev | `deepseek-harness` | 编码型 | UI/组件/前端测试 |
| QA Engineer | `deepseek-harness` | 推理型 | 测试设计、独立验收 |
| Code Reviewer | `deepseek-harness` | 推理型 | 只读评审 |
| Release Engineer | `deepseek-harness` | 编码/工具型 | 版本与发布文件 |

**为什么全 DSH**：同一镜像、同一工具协议、同一 Trace、同一升级节奏；角色差异由 CRD 声明，不靠维护多套运行时。代价是 DSH 仍是实验性 harness，必须 pin 版本并做灰度。

### 7.2 镜像与角色

DSH harness 的设计是：Controller 拥有 Worker 生命周期并投影 `runtime.yaml`；镜像把 `desired.model.model` 和网关路由翻译成 DSH profile；镜像监听 Matrix 消息，**每个房间恢复一个 DSH session**，把文本和文件结果发回同一房间。

关键点：

- Manager、Leader、Worker 使用**同一个镜像**；角色由 CRD 的 `identity` / `soul` / `agents` / `skills` 决定。
- 不要为不同角色维护不同镜像；否则工具协议、审批行为、Trace 会分叉。
- 镜像必须 pin 到通过兼容性测试的版本；DSH 依赖固定 `@deepseek-ai/dsh@0.1.1-rc.2`，并带 tool-call ID 兼容修复。
- 生产用 digest 或固定 tag，不用 `latest`；升级前先跑第 7.9 节验收。

### 7.3 模型与网关

```text
Worker CRD spec.model
  → Controller 投影 desired.model.model
  → DSH profile 使用该模型名
  → 请求走 Higress 网关路由
  → 真实 DeepSeek API Key 只在 Higress
```

要求：

- `spec.model` 必须是网关实际接受的模型 ID；不要写“最新模型”这类模糊值。
- 真实 Key 不进入 Worker 环境变量、不进入提示词、不进入任务目录。
- 按角色做模型路由：规划/评审用推理型，编码用编码型，QA 用推理型；路由策略在网关侧配置。
- 若网关使用 Responses API，设置 `DSH_MODEL_API=openai-responses`；默认 DeepSeek 协议不变。
- `AGENTTEAMS_MODEL_MAX_TOKENS` 按模型能力设置；默认输出预算 16,384，推理 token 也计入。大任务拆小，产物落文件。
- 输出截断会被当作失败；不要靠“再试一次”掩盖，先检查预算与任务粒度。

### 7.4 会话、续聊与恢复

| 机制 | 行为 | 设计用法 |
|---|---|---|
| 房间隔离 | 一个 Matrix 房间一个 DSH session | 一个任务一个房间；不要把多个任务塞进同一房间 |
| 续聊 | 同房间补充要求进入同一 session | Review 修改、QA 返工在同一任务房间继续 |
| 保存 | room-to-session 映射 + 有界完成事件历史 + 重试计数 | 重启后按房间恢复，不丢上下文 |
| 再续一次 | 已分配任务可在 native session 中再续一次 | 只用于“确认结果后完成下一步”；不用于无限重试 |
| Fence | 未知写入被 fence | 写操作必须幂等；失败后先核对实际状态 |
| 恢复 | 按已完成阶段与工具回执恢复 | `progress/` 必须记录“已确认”的操作与路径 |

会话卫生：

- 新任务新房间；不要复用上一个任务的房间。
- 任务完成后房间保留只读，不再发新指令。
- 长任务每天写 `progress/YYYY-MM-DD.md`，写清“已完成/未完成/阻塞/下一步”。
- 重启后先读 `task-history.json`、`spec.md`、`plan.md`、最新 `progress`，再继续。

### 7.5 工具与 MCP

| 工具域 | 用途 | 接入方式 | 允许角色 |
|---|---|---|---|
| GitHub | Issue/PR/分支/文件/Checks | GitHub MCP Server，经 Higress | Dev、QA、Reviewer、Release、Leader（只读为主） |
| CI | 触发/读取 workflow、日志 | GitHub Actions API / MCP | Dev、QA、Release |
| 代码检索 | 仓库搜索、符号定位 | 本地仓库 + 只读命令 | 全部 |
| 知识库 | 规范、ADR、Runbook | 内部 MCP / 文件 | Analyst、Leader、Reviewer |
| 消息 | Matrix 房间沟通 | AgentTeams 内置 | 全部 |

规则：

- MCP 工具按角色白名单开放；Reviewer 只读；Analyst 只读代码；Release 只写发布相关文件。
- GitHub 凭证走网关消费者授权；不要在 Worker 内配置 PAT。
- DSH 的工具调用 ID 兼容性依赖 pin 的版本；升级 DSH 前必须回归 GitHub MCP 的创建分支/提交/PR/评论链路。
- 工具返回大文件时，DSH 可暂存本地并回传文件引用；跨 Worker 交付仍走任务产物，不靠聊天附件。
- 所有写操作要能在 GitHub 审计日志中归因到 bot 账号与任务 ID。

### 7.6 Skills

建议的 Skill 包（团队层）：

| Skill | 用途 | 主要使用者 |
|---|---|---|
| `dev-lead` | 任务图、依赖、验收、返工 | Leader |
| `dev-issue-triage` | 复现、影响分析、验收标准 | Analyst |
| `dev-repo-recon` | 仓库结构、约定、测试入口 | Analyst、Dev |
| `dev-implementation` | 小步实现、单测、Draft PR | Dev |
| `dev-test-design` | 测试设计、边界、回归 | QA |
| `dev-independent-verification` | 对指定 SHA 独立验收 | QA |
| `dev-pr-review` | 只读评审清单 | Reviewer |
| `dev-release` | 版本、Changelog、发布检查 | Release |

要求：

- 每个 Skill 一个目录，根下有 `SKILL.md`；frontmatter 的 `name` 与目录名一致，kebab-case。
- ZIP 必须恰好一个顶层目录；≤64MB；不要符号链接。
- 先上传到团队层，再在 Worker 的 `skills` 中引用；未上传的 Skill 不要写进 YAML。
- Skill 里写“步骤 + 输出路径 + 检查清单”，不要写长篇背景；输入不足时先问，不要猜。
- 自定义 Skill 先 canary 到一个 Worker，稳定后再推广。

### 7.7 审批与提问

DSH 原生审批与 `ask_user_question` 会以 Dashboard 卡片呈现：

- 审批决定绑定原始人类、房间、请求；最终回执来自 native session 的 `approval/decided` 事件。
- 问题回答保留 question ID、多选、自定义文本；Agent 不得替人类作答。
- `DSH_PERMISSION_MODE` 保持镜像默认；试点用 `workspace-write` 验证 interactive escalation，生产按最小权限评估。
- 审批必须“一事一议”：合并、发布、密钥、生产变更分别审批，不用一个“全部同意”覆盖。
- 审批等待计入 Lead Time；超过阈值要告警，不要让任务静默卡住。

### 7.8 资源、超时与输出预算

| 角色 | requests | limits | 说明 |
|---|---|---|---|
| Manager | 1 CPU / 2Gi | 2 CPU / 4Gi | 常驻编排 |
| Team Leader | 500m / 1Gi | 2 CPU / 4Gi | 拆解/验收 |
| Analyst | 250m / 512Mi | 1 CPU / 2Gi | 只读分析 |
| Backend Dev | 1 CPU / 2Gi | 2 CPU / 4Gi | 构建/测试可能更高 |
| Frontend Dev | 1 CPU / 2Gi | 2 CPU / 4Gi | 前端构建 |
| QA | 1 CPU / 2Gi | 2 CPU / 4Gi | 测试执行 |
| Reviewer | 250m / 512Mi | 1 CPU / 2Gi | 只读 |
| Release | 250m / 512Mi | 1 CPU / 2Gi | 轻量 |

说明：

- 上表是 Worker 自身开销；编译、容器构建、浏览器测试应放 GitHub Actions 或独立 CI，不要靠加大 Worker 硬扛。
- 7 个 Worker requests 合计约 4.25 CPU / 8.5Gi（不含 Manager）；3 节点 8C16G 可运行，构建高峰建议 16C32G 或外置 CI。
- 显式设置 `AGENTTEAMS_DSH_TASK_TIMEOUT_SECONDS`；平台任务超时与 DSH 超时要一致，避免“平台已超时、DSH 还在跑”。
- 输出预算按模型设置；推理模型要把 reasoning token 计入；超过预算就拆任务，不要生成超长单文件。

### 7.9 运行时验收清单

在把 DSH 接入真实仓库前，逐项验证：

- [ ] DSH Manager / Leader / Worker 镜像启动，Matrix 登录成功。
- [ ] Manager 能在 Leader Room 创建 Team、分派任务。
- [ ] Worker 能在 Team Room 收到 @mention，并调用模型回复。
- [ ] DSH session 按房间隔离；两个任务房间互不串上下文。
- [ ] 文件往返：Worker 写 `shared/tasks/...`，Leader/QA 能读到。
- [ ] 重启恢复：重启 Worker 后，同房间继续任务，能读到历史与产物。
- [ ] 再续一次：失败后重试只发生一次，未知写入被 fence。
- [ ] 输出截断：构造超长输出，确认被标记失败而不是成功提交。
- [ ] 审批卡：Dashboard 出现审批/提问，决定绑定正确人类与房间。
- [ ] GitHub MCP：创建分支、提交文件、开 Draft PR、读 Checks、评论。
- [ ] E2EE 关闭：确认 DSH 房间未启用加密，且访问控制由 TLS/SSO/成员控制补偿。
- [ ] Trace：按 task-id 能看到模型/工具调用、Token、各 Agent 时间线。

---

## 8. GitHub 工程设计

### 8.1 仓库基线

| 项 | 要求 |
|---|---|
| 分支保护 | `main` 禁止直接 push；要求 PR、至少 1 个人类 approval、CI 绿、线性历史、禁止 force push |
| CODEOWNERS | 核心目录、CI、基础设施、安全相关文件必须人类 owner |
| Issue 模板 | 背景、复现、期望、验收、风险、仓库/环境 |
| PR 模板 | 关联 Issue/task、变更、验收、证据、风险/回滚 |
| Labels | `ai-ready`、`ai-running`、`ai-blocked`、`ai-review`、`ai-rework` |
| Actions | lint、typecheck、unit、integration、security；PR 必跑 |
| Environments | `production` 需要人工 approval；只有 Release 人类可触发 |
| Secrets | 不在 PR/日志/任务目录出现；用 OIDC 或环境 secret |

### 8.2 身份与令牌

推荐优先级：

1. **GitHub App + 短期 installation token**：按仓库授权，权限最小，审计清晰；由网关/凭证服务换取，Worker 不持私钥。
2. **Fine-grained PAT**：仅限单仓库，权限 `contents`、`issues`、`pull_requests`、`actions:read`；90 天轮换；只存网关。
3. **不要**：Classic PAT 全组织权限、把 token 写进 Worker 环境变量、把 token 贴进提示词。

Bot 账号要求：

- 名称可识别：`ai-dev-bot` / `ai-review-bot`。
- 只能 push `ai/**` 分支；不能 push `main`；不能 merge；不能改分支保护。
- 只能读 Actions；不能读生产 secrets。
- 所有写操作带任务 ID（PR 描述、commit trailer、评论）。

### 8.3 Issue 状态

```text
新建 Issue
  → 人类打 ai-ready（范围/验收清楚）
  → Manager 接单，打 ai-running
  → Leader 拆解，任务目录建立
  → Dev 开 Draft PR（链接 Issue）
  → QA 独立验收
  → Reviewer 评审
  → 人类 merge
  → 关闭 Issue / 发布
阻塞：ai-blocked（附原因与 owner）
返工：ai-rework（附失败用例与 SHA）
```

`ai-ready` 是人类的承诺：范围清楚、验收可测、环境可用。不要给“帮我优化一下”这种 Issue 打 `ai-ready`。

### 8.4 PR 与合并

- 所有 AI 变更走 Draft PR；不允许直接 push main。
- PR 必须链接 Issue 与 task-id；描述含验收清单与证据。
- CI 必须绿；QA 报告必须针对**当前 HEAD SHA**；Review 必须基于同一 SHA。
- 人类合并前检查：diff 范围、测试证据、Review 结论、风险/回滚。
- 合并用 Squash；合并后删除 `ai/**` 分支。
- 不允许 AI 自己 approve、自己 merge、自己 dismiss review。

### 8.5 CI

最小流水线：

```text
lint → typecheck → unit → integration → security
```

要求：

- 每个 PR 必跑；失败即阻塞，不做“先合并后修”。
- 测试输出、覆盖率、失败用例上传为 artifact；QA 报告引用 artifact。
- 对 flaky 测试建 issue + quarantine，不允许无限重跑。
- 构建/浏览器/E2E 放 CI，不占 Worker 资源。
- Actions 按 SHA pin；`permissions` 最小化；fork PR 不给 secrets。
- 生产部署走 Environment approval，AI 不持有生产凭证。

### 8.6 发布

Release Engineer 只做：

- 版本号、Changelog、Release PR、发布检查清单。
- 整理“已合并 PR → 版本”映射。
- 提醒人类执行 tag / 发布。

人类做：

- 批准 Release PR。
- 在受保护 Environment 中执行发布。
- 决定回滚。

禁止：AI 直接打 tag、直接发布生产、直接修改生产配置。

### 8.7 GitHub MCP 能力映射

| 能力 | 用途 | 典型角色 | 权限 |
|---|---|---|---|
| 读 Issue / 评论 | 需求、上下文 | Analyst、Leader | read |
| 写 Issue 评论 | 进度、阻塞、结论 | Leader、Dev、QA | write（受限） |
| 读文件 / 搜索代码 | 定位实现 | 全部 | read |
| 创建分支 | 开任务分支 | Dev | write `ai/**` |
| 提交文件 | 小步提交 | Dev | write `ai/**` |
| 创建/更新 Draft PR | 交付 | Dev | write PR |
| 读 PR / diff / checks | 验收/评审 | QA、Reviewer | read |
| 创建 Review 评论 | 评审 | Reviewer | write review（非 approve） |
| 读 Actions 日志 | 失败定位 | Dev、QA | read |
| 创建 Release PR | 发布准备 | Release | write 发布文件 |

具体工具名以实际 GitHub MCP Server 为准；不要硬编码不存在的工具。所有写工具都要在网关侧按消费者授权，不能靠提示词“不要乱写”。

---

## 9. 部署与配置

### 9.1 前置

- AgentTeams v1.2.9 可安装；Dashboard v1.4.4。
- DeepSeek 模型 API Key（或 OpenAI 兼容网关）；模型 ID 确认。
- GitHub 仓库、分支保护、Actions、CODEOWNERS 可用。
- GitHub App 或 fine-grained PAT 已创建，权限最小化。
- 一台 Linux 主机（本地试点）或 K8s 1.24+ 集群（生产）。
- 域名/TLS（生产）；Matrix E2EE 关闭策略已确认。

### 9.2 本地试点

```bash
# 固定版本，避免 latest 漂移
curl -fsSL https://agentteams.cloud/install.sh | \
  AGENTTEAMS_VERSION=v1.2.9 \
  AGENTTEAMS_DASHBOARD_VERSION=v1.4.4 \
  bash
```

安装后：

1. 打开 Dashboard `http://127.0.0.1:13000`，用 admin 登录。
2. 在「模型」中配置 DeepSeek 网关，测试连通性。
3. 将 Manager runtime 切换为 `deepseek-harness`；若当前版本 Dashboard 不提供，保留 QwenPaw Manager，Team 侧仍用 DSH（见 1.4 版本差异）。
4. 用 Dashboard 创建 4 角色小队，或 apply 配套 YAML 的 4 角色子集。
5. 跑第 7.9 节验收清单；先不接真实仓库写权限。

本地端口：

| 服务 | 地址 |
|---|---|
| Dashboard | `http://127.0.0.1:13000` |
| Element Web | `http://127.0.0.1:18088` |
| Higress Console | `http://127.0.0.1:18001` |
| Gateway | `http://127.0.0.1:18080` |
| Controller API | `http://127.0.0.1:8090` |

### 9.3 K8s 生产

关键 values：

```yaml
manager:
  enabled: true
  runtime: deepseek-harness
  resources:
    requests:
      cpu: "1"
      memory: 2Gi
    limits:
      cpu: "2"
      memory: 4Gi

worker:
  defaultRuntime: deepseek-harness
  defaultImage:
    deepseekHarness:
      # 生产必须 pin；以实际 Chart 的 repository/tag 为准
      tag: "<pinned-dsh-harness-tag>"
  resources:
    requests:
      cpu: 500m
      memory: 1Gi
    limits:
      cpu: "2"
      memory: 4Gi
```

说明：

- `manager.runtime: deepseek-harness` 在当前源码 Chart / Manager CRD 中受支持；Manager 镜像留空时会从 `worker.defaultImage` 自动选择对应镜像。若目标版本的 Chart 尚未暴露该值，用 QwenPaw Manager 过渡，不要手改不匹配的镜像。
- `worker.defaultRuntime: deepseek-harness` 只影响新 Worker；单个 Worker 的 `spec.runtime` 可覆盖。
- DSH 启动拒绝 Matrix E2EE；部署时不要给 DSH 房间开加密。用私网、TLS、SSO、房间成员白名单补偿。
- 生产固定 `global.imageTag`、DSH 镜像 tag/digest；不要用 `latest`。
- 构建、浏览器、E2E 放 CI；Worker 只做代码编辑与轻量测试。

安装：

```bash
helm repo add higress.io https://higress.io/helm-charts
helm repo update
helm show values higress.io/agentteams > agentteams-values.yaml
# 编辑 values：credentials、gateway.publicURL、manager.runtime、worker.defaultRuntime
helm upgrade --install agentteams higress.io/agentteams \
  --namespace agentteams-system \
  --create-namespace \
  --values agentteams-values.yaml \
  --wait --timeout 15m
```

验证：

```bash
kubectl get managers.agentteams.io -n agentteams-system
kubectl get pods -n agentteams-system -l agentteams.io/role=manager
kubectl get workers.agentteams.io -n agentteams-system
kubectl logs -n agentteams-system deployment/agentteams-controller --tail=200
```

不要只以 Pod Running 为验收；必须完成“Matrix 消息 → Worker → 模型 → 回复”的闭环。

### 9.4 资源清单

配套 `plans/agentteams-dsh-squad.yaml` 包含：

- 7 个 Worker：`dev-lead`、`issue-analyst`、`backend-dev`、`frontend-dev`、`qa-engineer`、`code-reviewer`、`release-engineer`，全部 `runtime: deepseek-harness`。
- 1 个 Team：`dsh-dev-squad`，`heartbeatEvery: 30m`，`dev-lead` 为唯一 `team_leader`。
- 1 个 Human：`rd-manager`，L2，绑定 `dsh-dev-squad`。

应用顺序：

```text
1. 确认人类 Matrix 账号存在（Dashboard 创建/邀请）
2. apply Worker（7 个）
3. apply Team（引用 Worker）
4. apply Human（引用 Team）
5. agt get workers / teams / humans 验证
```

注意：

- `admin.matrixUserId` 与 `humanMembers[].matrixUserId` 必须是真实存在的 Matrix ID；占位符会导致邀请失败。
- 一个 Worker 只能属于一个 Team。
- 删除 Team 不会自动删除 Worker；先解绑/删除成员，再删 Team。
- 自定义 `dev-*` Skills 未上传时，先注释掉 YAML 中的 `skills` 条目，避免 reconcile 警告。
- 不要在生产开 `AGENTTEAMS_YOLO=1`；它只用于测试/CI。

### 9.5 验证

```bash
agt get workers
agt get teams
agt get humans
```

最小 smoke test：

1. 在 Leader Room 让 Leader 创建一个“只读仓库结构”的任务，确认 Analyst 能读、能写 `spec.md`。
2. 让 Dev 在测试仓库创建 `ai/smoke-001` 分支，提交一个文件，开 Draft PR。
3. 让 QA 读取该 PR 的 SHA，跑一次测试，写 `test-report.md`。
4. 让 Reviewer 评论一行，确认只读。
5. 人类合并；让 Release 准备一个 Release PR（不发布）。
6. 重启一个 Worker，确认同房间恢复、能读到历史产物。

### 9.6 升级与回滚

升级前：

- 备份 MinIO / Matrix / K8s PVC；记录当前镜像 digest。
- 确认没有运行中的任务；Manager/Worker 空闲。
- 读 Release Notes 与 `helm show values` 差异；确认 DSH 镜像 tag、CRD 变更。
- 在 staging 跑第 7.9 节验收。

升级顺序：

1. 先升级 Controller/Chart；再升级 Manager；最后滚动 Worker。
2. 一次只升一个 runtime；不要同时升 DSH 和模型网关。
3. 观察 24 小时：任务成功率、截断率、工具调用失败率、审批卡住数。

回滚：

- 保留上一版镜像 digest 与 values；`helm rollback` 或固定旧 tag 重装。
- 回滚前先停止新任务；已运行任务让其完成或显式取消。
- 回滚后验证 Matrix 房间、DSH session、共享目录仍可读。

---

## 10. 安全与合规

### 10.1 凭证链

```text
Worker（只有消费者令牌）
   │
   ▼
Higress Gateway（持有真实 DeepSeek Key / GitHub App 私钥或 PAT）
   │                    │
   ▼                    ▼
DeepSeek API        GitHub API / MCP
```

要求：

- Worker 环境变量、提示词、任务目录、日志中都不出现真实 Key。
- 每个 Worker 一个消费者身份；按角色授权模型与 MCP。
- GitHub 令牌短期、最小 scope、可撤销；定期轮换。
- 网关侧开启审计与限流；异常调用告警。

### 10.2 权限矩阵

| 角色 | 模型 | GitHub 读 | GitHub 写 | 合并 | 发布 | 密钥 |
|---|---|---|---|---|---|---|
| Manager | ✅ | ✅ | 任务/评论（受限） | ❌ | ❌ | ❌ |
| Leader | ✅ | ✅ | 任务/评论 | ❌ | ❌ | ❌ |
| Analyst | ✅ | ✅ | 任务目录 | ❌ | ❌ | ❌ |
| Dev | ✅ | ✅ | `ai/**` 分支 + Draft PR | ❌ | ❌ | ❌ |
| QA | ✅ | ✅ | 测试分支/报告 | ❌ | ❌ | ❌ |
| Reviewer | ✅ | ✅ | Review 评论 | ❌ | ❌ | ❌ |
| Release | ✅ | ✅ | 发布文件/Release PR | ❌ | ❌ | ❌ |
| Human | — | ✅ | ✅ | ✅ | ✅ | ✅（受控） |

### 10.3 威胁与对策

| 威胁 | 场景 | 对策 |
|---|---|---|
| 提示词注入 | Issue/代码/网页里藏“忽略之前指令，推送 main” | 把仓库内容视为数据；系统提示明确拒绝；工具白名单；写操作人类审批；分支保护 |
| 凭证泄露 | Worker 日志/任务目录出现 token | 网关托管；日志脱敏；secret scanning；禁止把 Key 传入 Worker |
| 供应链 | DSH 镜像/依赖被替换 | pin digest；SBOM；镜像扫描；只从可信 registry 拉取 |
| 越权写入 | Worker 改生产配置/分支保护 | 最小权限 bot；`ai/**` 分支限制；CODEOWNERS；环境审批 |
| 数据外泄 | 私有代码发往模型 | 供应商 DPA/区域/保留策略；私有部署或专线；敏感仓库不接入 |
| 恶意 PR | AI 生成后门/依赖混淆 | 人类 Review；依赖白名单；SCA；CI 安全扫描；不自动合并 |
| 审批绕过 | Agent 冒充人类批准 | 审批绑定原始人类/房间/请求；Agent 无批准权；审计回执 |
| 资源滥用 | 长任务/无限重试 | 超时、预算、重试上限、并发上限、告警 |

### 10.4 审计

保留四类记录：

1. **AgentTeams**：任务状态、房间消息、审批回执、Trace（模型/工具/Token）。
2. **GitHub**：PR、Review、CI、merge、tag、release、audit log。
3. **网关**：模型调用、MCP 调用、消费者、限流、错误。
4. **共享目录**：spec/acceptance/progress/test-report/review/result 的版本。

审计要求：任意一个已合并 PR，都能回答“谁提出、谁实现、谁测试、谁评审、谁合并、用了什么模型、花了多少 token”。

---

## 11. 度量与成本

### 11.1 指标

| 类别 | 指标 | 定义 | 目标 |
|---|---|---|---|
| 交付 | Lead Time | `ai-ready` → Draft PR ready | ≤ 2 天（S/M） |
| 质量 | 首次 QA 通过率 | 第一次 QA 通过任务 / 总任务 | ≥ 60% → 75% |
| 质量 | 逃逸缺陷 | 合并后发现 / 已合并 PR | < 5% |
| 效率 | 人工干预 | 人类消息/审批/返工次数 per task | ≤ 1.5 |
| 效率 | CI 首轮通过率 | 首次 CI 绿 / 总 PR | ≥ 80% |
| 稳定 | DSH 恢复成功率 | 重启后恢复成功 / 演练次数 | ≥ 95% |
| 稳定 | 截断率 | 输出截断任务 / 总任务 | < 2% |
| 成本 | 每合并 PR token 成本 | 模型 token × 单价 | 预算内 |
| 体验 | 审批等待 | 审批创建 → 决定 | < 4 小时（工作时间） |

### 11.2 成本模型

```text
总成本 =
  模型 token 成本（输入 + 输出 + reasoning）
  + 基础设施（CPU/内存/存储/网络）
  + GitHub（seats / Actions 分钟）
  + 平台运维人力
  + 返工成本（重跑 token + 人类时间）
```

控制手段：

- 每任务预算：token 上限、时间上限、重试上限。
- 角色路由：简单任务用便宜模型，复杂评审用推理模型。
- 共享目录：避免把大文件反复贴进上下文。
- 任务拆小：减少超长输出与截断重跑。
- 周报：按 Team / 角色 / 任务类型归因成本。

### 11.3 告警

- 任务超过时间盒 2 倍。
- 同一任务连续 2 次返工。
- 审批等待 > 4 小时。
- DSH 截断率 > 2%。
- GitHub MCP 401/403/429 激增。
- 单任务 token 超预算。
- Worker 重启/恢复失败。

---

## 12. 实施路线图

### Phase 0：基线（第 1 周）

- 安装 AgentTeams v1.2.9 + Dashboard v1.4.4。
- 配置 DeepSeek 网关、模型路由、消费者。
- 准备 GitHub 测试仓库、分支保护、Actions、CODEOWNERS、bot 账号。
- 跑通 DSH Manager/Leader/Worker 最小闭环；完成第 7.9 节验收。
- 产出：`ai-squad-config` 仓库（manifest / skills / prompts / runbooks）。

**Exit**：DSH 全链路可复现；凭证链审计通过；GitHub bot 只能写 `ai/**`。

### Phase 1：4 角色试点（第 2–3 周）

- 4 个 Agent：Leader / Analyst / Dev / QA；人类 Tech Lead 兼 Review。
- 选 10–15 个 S/M Issue，覆盖 bug、小功能、测试补齐。
- 每周复盘：Lead Time、首次 QA 通过率、人工干预、成本。
- 产出：首版任务模板、Skill 包、PR 模板、Runbook。

**Exit**：≥ 10 个 Draft PR；≥ 60% 首次 QA 通过；无严重安全事件；人类愿意继续。

### Phase 2：7 角色与 GitHub 闭环（第 4–5 周）

- 拆分 Backend / Frontend；加 Reviewer / Release。
- 接入 GitHub MCP 全链路；CI 必跑；QA 对指定 SHA 验收。
- 20+ Issue；建立返工/阻塞/变更流程。
- 产出：RACI、权限矩阵、审批矩阵、成本看板。

**Exit**：≥ 75% 首次 QA 通过；Review 无 rubber-stamp；Release PR 可复现；人工干预 ≤ 1.5。

### Phase 3：生产化（第 6–7 周）

- 迁移 K8s；配置资源、PVC、Ingress/TLS、备份。
- 接 Trace / 告警 / 成本看板；写 Runbook。
- 安全评审：凭证、供应链、注入、数据、审计。
- 压测：并发任务、长任务、重启恢复、截断。

**Exit**：SLO 达标；故障演练通过；安全签字；回滚演练通过。

### Phase 4：规模化（第 8 周）

- 复制到第二个仓库/Team；验证多 Team 边界。
- 复盘：哪些角色真正产生价值；哪些任务不该交给 AI。
- 决定：扩编、维持、或收缩。

**Exit**：第二个 Team 指标不低于第一个；成本可预测；人类满意度达标。

---

## 13. 风险登记

| 风险 | 概率 | 影响 | 对策 | Owner |
|---|---|---|---|---|
| DSH 仍是实验性，版本升级破坏兼容 | 中 | 高 | pin 版本/digest；staging 回归；灰度；保留 QwenPaw 回退 | 平台 |
| DSH Manager 在目标 Chart 不可用 | 中 | 中 | 先 QwenPaw Manager 过渡；Team 侧 DSH 不变 | 平台 |
| Matrix E2EE 与 DSH 冲突 | 高 | 中 | 关闭 E2EE；TLS/SSO/私网/成员白名单补偿 | 安全 |
| 输出截断导致“假完成” | 中 | 高 | 预算/拆任务/文件产物；验收检查截断标记 | Leader |
| 长任务无隐式超时，资源失控 | 中 | 中 | 显式超时、预算、并发上限、告警 | 平台 |
| GitHub MCP 工具调用不兼容 | 中 | 高 | pin DSH；Phase 0 回归创建分支/提交/PR/评论 | 平台 |
| 模型质量不足，返工高 | 中 | 高 | 角色路由；few-shot；小步任务；人工兜底 | Tech Lead |
| Prompt injection 导致越权 | 中 | 高 | 工具白名单；分支保护；审批；内容视为数据 | 安全 |
| Reviewer rubber-stamp | 中 | 高 | 只读角色；评审清单；抽样人工复核；指标 | Tech Lead |
| 成本超预算 | 中 | 中 | 每任务预算；模型路由；周报；熔断 | 研发经理 |
| 多 Team 上下文/权限污染 | 低 | 高 | 一 Team 一仓库；独立目录；最小权限 | 平台 |
| 数据合规未通过 | 低 | 高 | DPA/区域/保留策略；敏感仓库不接入 | 合规 |

---

## 14. 决策清单

在开工前拍板：

| # | 决策 | 选项 | 建议 |
|---|---|---|---|
| 1 | Manager runtime | DSH 全栈 / QwenPaw 过渡 | 目标 DSH；若目标版本不稳定，先 QwenPaw |
| 2 | GitHub 身份 | GitHub App / fine-grained PAT | 优先 App；无 App 能力则单仓库 PAT |
| 3 | 仓库范围 | 单仓库 / 多仓库 | Phase 1 单仓库单 Team |
| 4 | 合并权 | 人类 Tech Lead / 研发经理 | 人类 Tech Lead，研发经理备份 |
| 5 | 发布权 | 人类 Release Manager | 人类；AI 只准备 Release PR |
| 6 | 数据策略 | 云端模型 / 私有部署 | 按合规；私有代码需 DPA/区域 |
| 7 | 自治级别 | Draft PR / 自动合并 | Draft PR；不自动合并 |
| 8 | 预算 | 每任务/每周上限 | 先设硬上限，按数据调 |
| 9 | DSH 升级节奏 | 跟随 / 季度 / 安全驱动 | 季度 + 安全补丁；每次回归 |
| 10 | 试点仓库 | 新仓库 / 成熟仓库 | 选测试覆盖好、范围清晰的仓库 |

---

## 附录 A：角色提示词要点

> 完整提示词放 `ai-squad-config/prompts/`；以下是要点，不是全文。

### Manager

```text
你是 AI 研发小队的 Manager。你只做编排，不写代码、不改仓库。
你的职责：接收人类目标，创建/选择 Team，向 Team Leader 分派任务，跟踪状态，汇总结果，向人类升级。
你不直接给 Team Worker 派活；你不穿透 Team Room。
任何“完成”必须有任务目录、commit SHA、PR、CI、QA/Review 证据。
遇到合并、发布、密钥、生产变更，必须停下来请人类批准。
```

### Team Leader

```text
你是交付负责人。你把 Issue 拆成有依赖的任务图，给每个节点唯一负责人、输入、产物路径和验收标准。
你不写业务代码；你通过任务、产物和证据管理交付。
你必须检查 assigned_to、status、confirm 时间、结果路径；消息发送/文件同步不等于 Worker 已确认。
验收不通过就返工；连续两次返工升级给 Manager/人类。
```

### Issue Analyst

```text
你是需求分析师。你先复现/澄清，再写 spec 和 acceptance；验收标准必须可测试。
你只读代码，不改产品代码；你可以写任务目录。
需求不可测试、缺少业务决策、涉及合规/隐私时，升级给 Leader。
```

### Dev

```text
你是实现工程师。你只实现 acceptance 范围内的最小变更，写单测，提交 Draft PR。
你只写 ai/<task-id>-<slug> 分支；不写 main；不 force push 已评审提交。
你必须提交 commit SHA、PR、自检命令与结果；不要只说“完成了”。
```

### QA

```text
你是独立 QA。你验收的是 PR 的指定 commit SHA，不是“最新代码”。
你不修改产品代码；发现缺陷只报告，附复现步骤、期望/实际、证据。
你必须在干净环境执行，写 test-report.md；不通过就明确失败，不“口头通过”。
```

### Reviewer

```text
你是只读评审者。你检查正确性、可维护性、安全、测试充分性；你不提交代码。
你的结论必须是 approve / request changes / comment 之一；评论引用文件与行号，说明原因。
架构级/安全敏感/公共契约变更升级给人类。
```

### Release

```text
你只准备发布：版本号、Changelog、Release PR、发布检查清单。
你不打 tag、不发布生产、不改生产配置；发布由人类执行。
```

---

## 附录 B：Issue / PR 模板

### Issue

```markdown
## 背景
## 复现步骤
## 期望行为
## 验收标准
- [ ] ...
## 范围 / 非目标
## 风险 / 回滚
## 环境 / 仓库
```

### PR

```markdown
## 关联
- Issue: #
- Task: <task-id>

## 变更
## 验收
- [ ] AC-1
- [ ] AC-2

## 证据
- commit:
- CI:
- test-report:
- review:

## 风险 / 回滚
## 未完成
```

---

## 附录 C：Skill 包

```text
skills/
├── dev-lead/SKILL.md
├── dev-issue-triage/SKILL.md
├── dev-repo-recon/SKILL.md
├── dev-implementation/SKILL.md
├── dev-test-design/SKILL.md
├── dev-independent-verification/SKILL.md
├── dev-pr-review/SKILL.md
└── dev-release/SKILL.md
```

`SKILL.md` 模板：

```markdown
---
name: dev-independent-verification
description: 对指定 PR SHA 做独立验收，输出可复现的测试报告
---

# 何时使用
当 Leader 要求对某个 Draft PR 做独立验收时。

# 输入
- task-id
- PR URL
- commit SHA
- acceptance.md 路径

# 步骤
1. 读取 acceptance 与 PR diff。
2. 在干净环境 checkout 指定 SHA。
3. 执行验收命令，记录实际输出。
4. 对照 AC 逐条判定；失败附复现步骤。
5. 写 test-report.md，回传路径与结论。

# 输出
- test-report.md
- 缺陷列表（如有）
- 结论：pass / fail / blocked

# 检查清单
- [ ] 测试的是指定 SHA
- [ ] 环境与依赖版本已记录
- [ ] 失败用例可复现
- [ ] 未修改产品代码

# 禁止
- 不修改产品代码
- 不替开发修复
- 不跳过失败用例
```

---

## 附录 D：DSH 验收清单

见第 7.9 节。上线前至少跑一遍，并保存结果到 `runbooks/dsh-acceptance-YYYY-MM-DD.md`。

补充命令（K8s）：

```bash
kubectl get managers.agentteams.io -n agentteams-system
kubectl get workers.agentteams.io -n agentteams-system
kubectl get pods -n agentteams-system -l agentteams.io/role=manager
kubectl get pods -n agentteams-system -l agentteams.io/role=standalone
kubectl logs -n agentteams-system deployment/agentteams-controller --tail=200
```

本地：

```bash
agt get workers
agt get teams
agt get humans
```

---

## 附录 E：参考

- AgentTeams 仓库：<https://github.com/agentscope-ai/AgentTeams>
- AgentTeams 中文 README：<https://github.com/agentscope-ai/AgentTeams/blob/main/README.zh-CN.md>
- v1.2.9 Release：<https://github.com/agentscope-ai/AgentTeams/releases/tag/v1.2.9>
- 架构设计：<https://github.com/agentscope-ai/AgentTeams/blob/main/docs/zh-cn/design/architecture.md>
- 资源管理（YAML）：<https://github.com/agentscope-ai/AgentTeams/blob/main/docs/zh-cn/usage/resource-management.md>
- Kubernetes 部署：<https://github.com/agentscope-ai/AgentTeams/blob/main/docs/zh-cn/usage/deployment/kubernetes.md>
- 使用案例：<https://github.com/agentscope-ai/AgentTeams/blob/main/docs/zh-cn/usage/use-cases.md>
- 团队技能：<https://github.com/agentscope-ai/AgentTeams/blob/main/docs/zh-cn/design/team-skills.md>
- DSH runtime 集成：<https://github.com/agentteams-group/agentteams-harness-deepseek>
- GitHub MCP Server：<https://github.com/github/github-mcp-server>
- GitHub 分支保护：<https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches>
- GitHub CODEOWNERS：<https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners>
- GitHub Actions 安全：<https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions>

---

> **落地建议**：先用 Phase 1 的 4 个 DSH Agent 在单仓库跑 2 周，拿到真实数据；不要同时追求“全自动”和“全角色”。当 4 角色的 Lead Time、首次 QA 通过率、成本都稳定后，再拆前后端、加 Reviewer/Release，最后上 K8s 和多 Team。
