# 02 - 内容记录与追溯规范

- **规范版本**：`v1.0-draft`（草案期状态；正式合入前仓库生效版本口径见 §1.1）
- **依赖上位规范**：`spec/00-glossary.md`（`v1.0-rc`）、`spec/01-project-docs.md`（`v1.0-draft`）
- **上位依据**：`workbench/decisions.md`（`D-001`–`D-003`、`D-008`–`D-010`、`D-017`–`D-022`）
- **约束关系**：本规范为 `00-glossary.md` 的记录与审计子规范，仅收紧细则、不放宽任何总纲下限；规范性关键词（**必须** / **严禁** / **应当** / **可以**）、禁用模糊词清单、生命周期 Profile（`P1-Explore` / `P2-Dev` / `P3-Release` / `P2-Maint` / `P3-Maint`）、8 岗位枚举（`A-PM | A-BA | A-Arch | A-Dev | A-QA | A-Review | A-UIUX | A-OPS`）、人类四域（`H-PO | H-TL | H-QA | H-Delivery`）以及单人唯一人类标识 `OWNER` 均严格沿用 `00-glossary.md` 与 `01-project-docs.md`。
- **等效判定与无 VCS 纯文本说明**：本规范完全工具中立、不绑定特定版本控制或托管实现。凡涉及版本控制或自动化核验的语义，均按下列中立定义在纯文本/无 VCS 流程中等效执行：
  - **受控版本提交 / 历史改写（禁强推）**：等效为“在受控哈希登记表中按顺序追加快照摘要，严禁覆盖或删改已登记条目”。
  - **合并原子条件更新**：等效为“锁定单一合并队列，串行完成全量扫描与登记写入”。
  - **检查脚本非零退出码 / 自动扫描**：等效为“复核人在受控核验记录中逐项填写 `PASS` / `BLOCKED` 结论及具体未通过项；任一必查项为 `BLOCKED` 或缺失记录即阻断合入/发布”。
  - **结构化记录格式**：示例采用键值对文本与逐行 JSON（`.jsonl`）；任意可机检且无损往返的纯文本结构（等效 YAML / JSON / CSV）均符合要求。
- **职责边界**：本规范仅定义四账目录结构、字段契约、候选摘要、验证证据可信度、冻结替代、撞号消歧、受控注册表与里程碑归档；多 Agent 并发写域调度、连续返工熔断阈值与异常恢复状态机由 `03-multi-agent-collab.md` 承担，本规范不越界定义。

---

## 1. 适用范围、规范版本与模块激活条件

### 1.1 规范版本口径与依赖边界

每条受控记录**必须（MUST）** 标注首次创建时仓库生效的 `spec_version`（以当次生效的 `00-glossary.md` 及本规范声明版本为准）。**原记录创建版本**与**本次候选适用版本**分离判定：已冻结历史记录的 `spec_version` **严禁（MUST NOT）** 原地回改；重开、返修或升版后未完成的改动**必须（MUST）** 追加新核验记录并绑定当次生效版本。

本规范覆盖两层能力：
- **`CORE`（不可裁剪内核）**：最小留痕底线、执行主体与责任归属标识、独立于四账目录的最小受控注册表与创世锚点、可信验证证据（`VER`）与候选内容摘要绑定。
- **`MOD-AUDIT`（可插拔审计模块）**：按生命周期 Profile 分为轻量级 `MOD-AUDIT(Lite)` 与全量 `MOD-AUDIT(Full)`，覆盖四账“一事一文件”目录布局、派生状态快照、轻/重模板、单向有向无环追溯、冻结替代、防并发 ID 校验、双冻结撞号消歧与里程碑归档。

### 1.2 Profile × 环境开关生效边界与子款激活矩阵

严格对齐 `00-glossary.md` §2.2 封闭映射表与 `G-10.4`；**基线划断规则（`G-10.3` / `G-10.5`）**：划断前已合规关闭的历史原件保持只读，纳入全量扫描但按创建时有效规则判定；新增、修改、重命名、被新任务引用的旧记录及沙盒转正候选，**必须（MUST）** 按当前生效档位与现行规则核验。

| Profile | 适用阶段 | `CORE`（`LOG-03.1`、`LOG-06`、`LOG-07`、`LOG-11`） | `MOD-AUDIT` 档位与激活子款 | `MOD-CLIENT` 联动边界 |
|---|---|---|---|---|
| `P1-Explore` | 概念验证与原型探索；命中硬退出条件须先升档 | 强制（最小留痕、`VER`、最小注册表与创世锚） | 可选（`CORE-only` 时不强求 `records/` 四账分目录） | 若合法升档并实际对外交付，启用 **`REL-only`**：仅激活 `REL` 相关的 `LOG-01`（`rel/`）、`LOG-03.2`（`REL` 列）、`LOG-05`、`LOG-08`、`LOG-09`、`LOG-10` |
| `P2-Dev` | 正式迭代开发与内部联调 | 强制 | 强制 **`MOD-AUDIT(Lite)`**：激活 `LOG-01`、`LOG-02`、`LOG-03.2`、`LOG-04`（`L1` 可内嵌）、`LOG-05`、`LOG-08`、`LOG-09`、`LOG-10`；`LOG-12` 仅在执行归档时激活 | 若实际对外交付，强制联动 `REL` 子能力 |
| `P3-Release` | 正式发版、客户验收与交付 | 强制 | 强制 **`MOD-AUDIT(Full)`**：全量激活 `LOG-01`–`LOG-12`（含 `L1` 独立 `TASK`+`VER`、全量追溯与里程碑归档） | 若实际对外交付，强制联动 `REL` 子能力 |
| `P2-Maint` | 源自 `P2-Dev` 的线上维护与缺陷修复 | 强制 | 强制 **`MOD-AUDIT(Lite)`**（继承 `P2` 审计强度） | 若实际对外交付，强制联动 `REL` 子能力 |
| `P3-Maint` | 源自 `P3-Release` 的线上维护与客户发版 | 强制 | 强制 **`MOD-AUDIT(Full)`**（继承 `P3` 审计强度） | 若实际对外交付，强制联动 `REL` 子能力 |

> **跨规范文档核验边界**：文档同步与“无文档影响声明”的实体义务仍由 `01-project-docs.md` 权威定义；本规范在 `MOD-DOCS` 启用时仅通过引用消费 `01` 的逐文档核验结论或 `DOC-07` 声明证据 ID，**不复制** `01` 的字段源或规则正文。
> **无客户与单人口径**：`has_external_client = 无` 时不得要求不存在的 `REL` 阻塞任务关闭；`human_mode = 单人` 时唯一人类标识为 `OWNER`（`actor_type = HUMAN`），可独立验收 Agent 产出，但除 `01` `DOC-13` 路径 ③ 自担责任外**严禁（MUST NOT）** 自审本人编写内容。

---

## 2. 固定目录布局、“一事一文件”与派生状态快照

### 2.1 固定目录与建议文件名布局

- **固定受控目录**（启用 `MOD-AUDIT` 时强制互斥）：`records/` 及其子目录 `adr/`、`req/`、`task/`、`ver/`、`inc/`、`rel/`、`index/`、`archive/<milestone>/`。
- **`CORE` 独立最小注册表目录**：`registry/` 属于 `CORE` 内核，**独立于**四账目录存在；在 `CORE-only` 模式下即可单独启用，存放受控名单与验证命令基线。
- **建议文件名**：以下 `<ID>.md`、`.jsonl`、`.yaml` 为默认建议命名；项目可通过受控配置映射等效文件名，但固定目录隔离与文件内含唯一 ID 的约束不变。

```text
registry/                       # CORE 最小受控注册表（独立于四账，仅旧配置授权人类维护）
├── actors.yaml                 # actor_id 唯一注册表
├── humans.yaml                 # 受控自然人、责任域与最高决策者名单
├── scopes.yaml                 # <SCOPE> 模块短码与互斥模块路径集
├── envs.yaml                   # 受控验证环境枚举 env_id
└── verify-commands.yaml        # 受控验证命令清单（含不可变历史版本/摘要）

records/                        # MOD-AUDIT 四账固定目录
├── snapshot.md                 # 派生状态视图（由冻结事件确定性生成，严禁手改）
├── adr/                        # 决策记录账（一事一文件，建议 <ADR-ID>.md）
├── req/                        # 需求规格台账（一事一文件，建议 <REQ-ID>.md）
├── task/                       # 任务交接单（一事一文件，建议 <TASK-ID>.md）
├── ver/                        # 独立验证证据单（一事一文件，建议 <VER-ID>.md）
├── inc/                        # 故障与返工复盘单（一事一文件，建议 <INC-ID>.md）
├── rel/                        # 客户发版权威台账（一事一文件，建议 <REL-ID>.md）
├── index/                      # 逐提交只追加索引（双写冲突以新冻结记录为权威）
│   ├── events.jsonl            # 状态跃迁 / 交接 / 阻塞 / 解除 / 归档冻结事件
│   ├── supersession.jsonl      # 替代关系追加索引
│   ├── tombstones.jsonl        # 归档/废弃 ID 保留占位（永不释放重用）
│   └── collisions.jsonl        # 极端双冻结撞号隔离与补偿映射记录
├── quarantine/                 # 同路径双冻结撞号受控隔离存储（按来源哈希并存只读）
└── archive/
    └── <milestone>/            # 里程碑归档只读目录（保留原相对子目录结构）
        └── ARCHIVE-INDEX.md    # 归档清单、成员来源引用与文件哈希摘要
```

#### 规则 LOG-01：固定四账目录布局与“一事一文件”命名（所属模块：`MOD-AUDIT`）
- **规则**：启用 `MOD-AUDIT` 时（含 `REL-only` 下的 `rel/`），历史记录**必须（MUST）** 按实体类型分目录存放于 `records/` 下对应固定子目录，每条正式记录**必须（MUST）** 独立为一个文件（“一事一文件”），文件名**必须（MUST）** 包含该记录自身的唯一追溯 ID，**严禁（MUST NOT）** 将多条独立历史记录合并写入单一共享流水文件。
- **客观判定标准**：
  1. `records/`、`registry/` 与 `docs/agent/`、`docs/dev/`、`docs/client/`、技术真相源目录及 `sandbox_paths` 物理路径无重叠、无嵌套、无跨目录别名/链接共享。
  2. 除 `snapshot.md`、`index/*.jsonl` 与 `registry/` 外，各类型子目录（含 `archive/<milestone>/` 同名子目录）下每个记录文件仅含 `1` 个主键 `id`，文件名含该 `id` 字符串，前缀与所在子目录类型一致。
  3. 同一子目录内不同文件的主键 `id` 不重复（同路径双冻结撞号按 `LOG-10` 移入 `records/quarantine/` 按来源哈希并存）。
- **反例**：将多条 `ADR` 合并写入单个 `adr-log.md`；把 `TASK` 单放进 `records/ver/`；文件名未包含追溯 ID。

#### 规则 LOG-02：派生状态快照（`D-022` `1A`）、解除阻塞契约与历史防篡改（所属模块：`MOD-AUDIT`）
- **规则**：`records/snapshot.md` 为**由冻结记录与状态事件确定性派生的视图**，**严禁（MUST NOT）** 人工手改总览文件正文。以下 **4 类状态触发**均**必须（MUST）** 先在 `records/` 落盘对应的冻结记录或 `records/index/events.jsonl` 追加事件，再从同一候选上的有效冻结事件集合确定性重建 `snapshot.md`：① 任务新建或状态跃迁（待办 / 进行中 / 阻塞 / 待验 / 关闭 / 取消）；② 跨岗位交接；③ 阻塞挂起或解除阻塞；④ 里程碑归档完成。合并或重建时：不同任务独立合并；同一对象按可验证的替代/关闭关系裁决；无唯一有效证据时**必须（MUST）** 标记冲突并阻断，**严禁（MUST NOT）** 复活已关闭任务。**解除阻塞**（移除快照中的阻塞项）**必须（MUST）** 引用一条已冻结的解除记录（`unblocked_by`）。`snapshot.md` 的变更历史同样受禁强推/防改写保护，且每次重建可逐提交回溯对账。
- **客观判定标准**：
  1. 用当前候选上的有效冻结记录与 `events.jsonl` 重新执行确定性派生，输出与提交的 `records/snapshot.md` 字节一致（差异数为 `0`）。
  2. 对比快照历史：任何被移除的阻塞项 ID 均存在对应冻结事件且含非空、可解析的 `unblocked_by` 记录 ID；无私删阻塞项。
  3. 同一任务在一支已关闭、另一支仍活跃时，重建结果按冻结时间与替代/关闭边唯一裁决（无唯一证据即输出冲突阻塞）；已关闭任务复活数为 `0`。
  4. 快照历史无非快进改写，引用的每个 `id` 均可在活跃区或归档区解析。
- **反例**：手工编辑 `snapshot.md` 删掉阻塞项红灯且无 `unblocked_by` 冻结记录；并发合并时直接取两份快照并集使已关闭任务复活；仅在 `snapshot.md` 记录替代或决策理由。

---

## 3. `Profile × 风险` 唯一路径、字段分层与前置审批契约

### 3.1 `Profile × 风险` 唯一通过路径表（绑定 `LOG-04`）

| 档位 / 风险 | 合法记录形态 | `approver_ids` 规则 | `VER` 证据形态 | 适用模板 |
|---|---|---|---|---|
| `MOD-AUDIT(Lite)` × `L1` | **单文件内嵌**（`records/task/<TASK-ID>.md`） | 显式 `["N/A-L1"]` | `embedded_ver`（**共享 `LOG-06` 完整证据字段**） | 模板 A（字段分层） |
| `MOD-AUDIT(Full)` × `L1` | **独立 `TASK` + 独立 `VER`** | 显式 `["N/A-L1"]` | 独立 `records/ver/<VER-ID>.md` | 模板 B（`L1` 独立子型） |
| 任意 `MOD-AUDIT` × `L2` | **独立 `TASK` + 独立 `VER`** | 授权域自然人（跨域联合签发） | 独立 `records/ver/<VER-ID>.md` | 模板 B（`L2/L3`） |
| 任意 `MOD-AUDIT` × `L3` | **独立 `TASK` + 独立 `VER`** | 授权自然人去重 `>=2` 或旧名单最高决策者（单人 `OWNER`） | 独立 `records/ver/<VER-ID>.md` | 模板 B（`L2/L3`） |

> **关键对齐**：两种 `VER`（内嵌 `embedded_ver` 与独立 `VER`）均采用**同一套 `LOG-06` 完整证据字段**；将“**被验候选的权威 `contributors` 引用**（`candidate_contributors_ref`）”与“**撰写 `VER` 的操作者**（`actor_id`）”严格分离，防自审交集检查针对 `candidate_contributors ∩ verifiers = ∅`，避免无意义的自我交集。

### 3.2 最小必填字段矩阵（绑定 `LOG-03.1`、`LOG-03.2`）

图例：`M` = 必填非空；`C` = 条件必填；`N` = 允许空值但须填显式标识/原因码；`—` = 不适用。

| 字段名 | 说明 / 层级 | `ADR` | `REQ` | `TASK` (L1) | `TASK` (L2/L3) | `VER` (独立) | `INC` | `REL` |
|---|---|---|---|---|---|---|---|---|
| `id` / `type` | 符合 `00-glossary` §7.2 正则（自动派生） | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `spec_version` | 创建时仓库生效版本（自动派生） | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `created_at_utc` | 真实 UTC 日历时间戳（自动派生） | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `time_source` | `VCS_COMMIT \| AUTOMATED_RUNNER \| MANUAL_UTC` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `init_event_ref` | 不可变首建提交/事件引用（重基不改） | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `backfilled` | 补登标记（超偏差阈值必填 `true` 与交接引用） | `C` | `C` | `C` | `C` | `C` | `C` | `C` |
| `actor_type` / `actor_id` | `HUMAN \| AGENT` 且命中 `registry/actors.yaml` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `owner_id` | 责任归属人（`H-*` 或单人 `OWNER`） | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `human_domains` | 受影响人类域数组（单人填 `["OWNER"]`） | `M` | `M` | `M` | `M` | `C` | `M` | `M` |
| `record_owner` | 唯一记录负责人 | `—` | `—` | `—` | `—` | `—` | `M` | `—` |
| `consolidation_owner` | 唯一整包负责人（默认并入 `contributors`） | `—` | `—` | `—` | `—` | `—` | `—` | `M` |
| `risk_level` | `L1 \| L2 \| L3` | `M` | `M` | `M`（`L1`） | `M`（`L2\|L3`） | `C` | `M` | `M`（`L3`） |
| `contributors` | 实质贡献者 `actor_id` 非空数组（与实际作者对账） | `M` | `M` | `M` | `M` | `C`（引用被验对象） | `M` | `M` |
| `verifiers` | 独立核验/验证者数组（与被验贡献者无交集） | `C` | `C` | `M` | `C`（由 `VER` 承担） | `M` | `C`（重大必含） | `M` |
| `approval_event_ref` | 冻结前置审批事件引用（`L2/L3` 必填） | `C` | `C` | `N`（`N/A-L1`） | `M` | `—` | `C`（重大必含） | `M` |
| `approver_ids` | 审批自然人数组；`L1` 显式 `["N/A-L1"]` | `C` | `C` | `N`（`["N/A-L1"]`） | `M` | `—` | `C`（重大必含） | `M` |
| `approved_at_utc` | 审批时刻（严格早于受控执行/写入时刻） | `C` | `C` | `—` | `M` | `—` | `C` | `M` |
| `approved_content_hash` | 获批目标 `candidate_content_hash` 或 `package_hash` | `C` | `C` | `—` | `M` | `—` | `C` | `M` |
| `upstream_ids` | **仅指向已存在上游记录**（DAG） | `C` | `N` | `N`（空填原因码） | `M` | `M`（已冻结 `TASK`/`INC`） | `C` | `M` |
| `empty_reason` | 上游/终态封闭原因码 | `C` | `C` | `C` | `C` | `—` | `C` | `—` |
| `candidate_version_id` | 工程候选版本标识（排除了事后证据） | `C` | `C` | `M` | `C`（取消空） | `M` | `C` | `M` |
| `candidate_content_hash` | 规范化工程候选内容摘要（见 `LOG-06`） | `C` | `C` | `M` | `C`（取消空） | `M` | `C` | `M`（另含 `package_hash`） |
| `baseline_version` | 已签业务验收基线版本 | `C` | `M` | `M` | `M` | `M` | `C` | `M` |
| `contract_version` | 接口契约版本（无接口填 `N/A-NO-API`） | `C` | `C` | `M` | `M` | `M` | `C` | `M` |
| `doc_evidence_refs` | 启用 `MOD-DOCS` 时引用 `01` 核验/声明 ID | `—` | `—` | `C` | `C` | `—` | `—` | `—` |
| `verdict` | 见 `LOG-06` 区分入账与放行（`PASS \| FAIL \| BLOCKED \| CANCELLED`） | `—` | `—` | `M` | `M` | `M` | `C` | `M` |
| `supersedes` | 替代的旧记录 ID 数组（无则省略） | `C` | `C` | `C` | `C` | `C` | `C` | `C` |

> **`REL` 专属交付结构化字段（直接消费 `01` `DOC-09`/`DOC-13` 单一判定）**：`manifest_path`、`manifest_hash`、`package_hash`、`delivery_path ∈ {MULTI_INDEPENDENT, SINGLE_AGENT_DRAFT, SINGLE_OWNER_AUTHORED}`、`redaction_review_ref`、`accuracy_review_ref`、`delivery_signoff_ref`、`dispatch_reverify_hash`、`dispatch_channel`、`self_responsibility_statement`（仅 `SINGLE_OWNER_AUTHORED` 必填固定原文）。

#### 规则 LOG-03：最小必填字段契约、`L2/L3` 前置审批与版本绑定（按子款归属）
- **LOG-03.1（`CORE`｜最小留痕底线与 `G-08` 前置审批契约）**：
  - **规则**：任何档位下的受控记录**必须（MUST）** 包含 `spec_version`、`created_at_utc`、`time_source`、`init_event_ref`、`actor_type`、`actor_id`、`owner_id`、`human_domains`（单人映射 `["OWNER"]`）、`contributors` 及适用内容摘要。`L2/L3` 受控执行/写入前**必须（MUST）** 冻结引用前置审批事件（`approval_event_ref`），记录自然人 ID（`approver_ids`）、授权域（`human_domains`）、审批时刻（`approved_at_utc`）与获批摘要（`approved_content_hash`），且满足 `approved_at_utc` 严格早于受控执行/写入时刻；`L2` 跨域覆盖全部受影响域，`L3` 覆盖双签或旧名单最高决策者（单人 `OWNER`）。
  - **客观判定标准**：① `created_at_utc` 通过真实 UTC 日历校验（拒绝如 `2026-02-31` 等非法日期）且与 `init_event_ref` 对账一致；② `L2/L3` 的 `approved_at_utc < execution_at_utc`（严格不等式），`approved_content_hash` 等于实际执行候选摘要，授权域与人数满足 `00-glossary.md` `G-08.2`/`G-08.3`。
  - **反例**：`created_at_utc` 填 `2026-02-31T00:00:00Z`；`L2` 先合入修改再补审批时间晚于提交时间的单据；`L3` 漏记授权域或用事后摘要覆盖 `approved_content_hash`。
- **LOG-03.2（`MOD-AUDIT`｜类型字段完整性与 `L1` 字段分层）**：
  - **规则**：启用 `MOD-AUDIT` 时，每条记录**必须（MUST）** 按 §3.2 矩阵完整具备 `M` 项及已触发的 `C` 项。`L1` 记录采用 `D-022` `2A` **字段分层**（保持一事一记录，不开按日批量聚合口子）：自动派生元数据由受控工具/流程生成并标注来源，人工仅须填写 **3–4 项核心语义字段**（原因码/无上游说明、变更摘要、回滚命令、适用时的文档影响说明）。
  - **客观判定标准**：① 缺失任一 `M` 项或已触发 `C` 项的记录数为 `0`；② `L1` 的 `approver_ids` 严格为 `["N/A-L1"]`，`L2/L3` 及 `REL` 不含 `N/A-L1`；③ 所有 `L1` 仍遵循一事一文件，不存在按日聚合多条独立小修的单文件记录。
  - **反例**：将一周 5 个无关错别字修补塞进同一份按日聚合 `L1` 文件；`L1` 缺失 `human_domains` 或将 `approver_ids` 留空。

### 3.3 轻/重两套模板与 `L1` 原因码语义对账

**封闭原因码枚举（`empty_reason`）与可机检 diff 特征绑定**：
- 上游可空（仅 `L1`）：
  - `TYPO_ONLY`：仅限非逻辑纯文本/注释/文档错别字改动，且单文件变更行数受项目上限约束、不得触及逻辑代码或配置键值行；
  - `TEST_ONLY`：仅限**新增**测试文件或新增用例，**严禁（MUST NOT）** 修改或删除既有测试断言（删除或修改既有断言自动升为 `L2`）；
  - `INTERNAL_REFACTOR`：须附既有测试全量通过且测试用例集数量未缩减的证据（行为不变证明）；
  - `COMMENT_ONLY`：仅注释行增删改，可执行语句 AST/语义无变化。
- 下游 `REL` 可空：`NO_EXTERNAL_CLIENT`（无外部客户项目）、`INTERNAL_ONLY`（有客户项目中的内部任务，须与 `REL` 交付覆盖对账）。
- 无 `VER`/`REL` 终态：`CANCELLED`（细分场景见 §3.4）。

#### 模板 A：L1 轻量内嵌模板（仅限 `MOD-AUDIT(Lite)` × `L1`，采用字段分层）

```yaml
# --- [自动派生元数据区：由工具/受控流程填充，禁止手改冒充] ---
id: TASK-<SCOPE>-<YYYYMM>-<UNIQ>
type: TASK
spec_version: v1.0-draft
created_at_utc: 2026-12-18T08:00:00Z
time_source: VCS_COMMIT
init_event_ref: <immutable-initial-event-or-commit-id>
actor_type: AGENT
actor_id: <registered-actor-id>
owner_id: <H-TL | OWNER>
human_domains: [<H-TL | OWNER>]
risk_level: L1
contributors: [<registered-actor-id>]
approver_ids: ["N/A-L1"]
upstream_ids: []
candidate_version_id: <candidate-version-id>
candidate_content_hash: <canonical-candidate-content-hash>
baseline_version: <baseline-id-or-tag>
contract_version: <contract-version-or-N/A-NO-API>
rel_empty_reason: INTERNAL_ONLY
embedded_ver:                            # 与独立 VER 共享 LOG-06 完整字段
  ver_id: VER-<SCOPE>-<YYYYMM>-<UNIQ>
  candidate_contributors_ref: <this-task-id>#contributors
  verifiers: [<independent-verifier-id>]
  candidate_version_id: <candidate-version-id>
  candidate_content_hash: <canonical-candidate-content-hash>
  baseline_version: <baseline-id-or-tag>
  contract_version: <contract-version-or-N/A-NO-API>
  command_id: <id-in-verify-commands.yaml>
  command_version_hash: <immutable-command-manifest-hash>
  working_dir: <repo-relative-path>
  env_id: <registered-env-id>
  run_source: AUTOMATED_RUNNER           # AUTOMATED_RUNNER | MANUAL_AUXILIARY
  run_id: <runner-execution-id>
  exit_code: 0
  assertion_count: 1
  covered_paths: [<modified-path>]
  assertion_map: "<断言→输入/观察→路径映射>"
  log_ref: "<原始日志存储路径>"
  log_sha256: <sha256>
  verdict: PASS
verdict: PASS

# --- [人工语义必填区：3–4 项] ---
empty_reason: TYPO_ONLY                  # 1. 上游为空原因码（绑定 diff 特征）
summary: "<本次改动一句话摘要>"            # 2. 改动摘要
rollback_cmd: "<可验证回滚命令或步骤>"      # 3. 回滚命令
doc_evidence_refs: ["<01-DOC-07声明ID>"] # 4. 启用 MOD-DOCS 时引用 01 证据
```

#### 模板 B：独立记录模板（`MOD-AUDIT(Full)` 全部任务，及任意档位 `L2`/`L3` 任务）

独立任务单 `records/task/<TASK-ID>.md`（单向 DAG：不回填未来 `ver_ids` 或 `downstream_rel`）：
```yaml
id: TASK-<SCOPE>-<YYYYMM>-<UNIQ>
type: TASK
spec_version: v1.0-draft
created_at_utc: 2026-12-18T08:00:00Z
time_source: VCS_COMMIT
init_event_ref: <immutable-initial-event-or-commit-id>
actor_type: AGENT
actor_id: <registered-actor-id>
owner_id: <H-TL | OWNER>
human_domains: [<H-TL>]                  # 跨域列全部受影响域；单人 ["OWNER"]
risk_level: L2                           # L1 (Full 独立) | L2 | L3
contributors: [<registered-actor-id>]
approval_event_ref: <frozen-approval-id> # L1 填 N/A-L1；L2/L3 必填
approver_ids: [<authorized-human-id>]    # L1 填 ["N/A-L1"]
approved_at_utc: 2026-12-18T07:55:00Z    # L2/L3 严格早于执行/写入时刻
approved_content_hash: <canonical-candidate-content-hash>
upstream_ids: [REQ-<SCOPE>-<YYYYMM>-<UNIQ>]
candidate_version_id: <candidate-version-id>
candidate_content_hash: <canonical-candidate-content-hash>
baseline_version: <baseline-id-or-tag>
contract_version: <contract-version-or-N/A-NO-API>
doc_evidence_refs: []                    # 启用 MOD-DOCS 时引用 01 证据
```

独立验证证据单 `records/ver/<VER-ID>.md`（单向指回已冻结 `TASK` 与工程候选）：
```yaml
id: VER-<SCOPE>-<YYYYMM>-<UNIQ>
type: VER
spec_version: v1.0-draft
created_at_utc: 2026-12-18T08:10:00Z
time_source: AUTOMATED_RUNNER
init_event_ref: <immutable-initial-event-or-commit-id>
actor_type: AGENT
actor_id: <ver-writer-actor-id>          # 撰写 VER 的操作者
owner_id: <H-QA | OWNER>
upstream_ids: [TASK-<SCOPE>-<YYYYMM>-<UNIQ>]
candidate_contributors_ref: TASK-<SCOPE>-<YYYYMM>-<UNIQ>#contributors
verifiers: [<independent-verifier-id>]   # 与 candidate_contributors 交集为空
candidate_version_id: <candidate-version-id>
candidate_content_hash: <canonical-candidate-content-hash>
baseline_version: <baseline-id-or-tag>
contract_version: <contract-version-or-N/A-NO-API>
command_id: <id-in-verify-commands.yaml>
command_version_hash: <immutable-command-manifest-hash>
command_exec: "<实际执行命令>"
working_dir: <repo-relative-path>
env_id: <registered-env-id>
run_source: AUTOMATED_RUNNER
run_id: <runner-execution-id>
exit_code: 0
assertion_count: 3
covered_paths: [<modified-path>]
assertion_map: "<断言→输入/观察差异→路径映射>"
log_ref: "<原始输出存储路径>"
log_sha256: <sha256>
verdict: PASS                            # 入账允许 FAIL/BLOCKED；放行仅限 PASS
```

#### 规则 LOG-04：模板分档适用与 `L1` 原因码语义对账（所属模块：`MOD-AUDIT`）
- **规则**：严格按 §3.1 表执行模板分档：`MOD-AUDIT(Lite)` 的 `L1` 任务**可以（MAY）** 使用模板 A；`MOD-AUDIT(Full)` 的 `L1` 任务及任意档位的 `L2`/`L3` 任务**必须（MUST）** 使用模板 B（独立 `TASK` 与独立 `VER`）。`L1` 原因码**必须（MUST）** 命中封闭枚举并与实际变更 diff 特征一致；误报处置与周期性抽检直接对齐 `01-project-docs.md` `DOC-07`。
- **客观判定标准**：
  1. `Full` 档 `L1` 及任意 `L2`/`L3` 中使用内嵌 `embedded_ver` 的数量为 `0`。
  2. 所有原因码命中封闭枚举且通过 diff 语义特征校验：`TEST_ONLY` 未删改既有断言；`TYPO_ONLY` 未触及逻辑/配置键值；`INTERNAL_REFACTOR` 既有测试全绿且用例集未缩减。
- **反例**：`Full` 档 `L1` 仍用内嵌模板；用 `TEST_ONLY` 删改失败断言使测试变绿；用 `TYPO_ONLY` 修改业务字符串字面量。

### 3.4 单向有向无环追溯、终态细分与 `REL` 承接

| 任务类型 / 终态 | 唯一写入方向（DAG 边） | 必填证据与闭环对账 | 封闭可空条件 |
|---|---|---|---|
| 内部小修（`L1`） | 启动指向已有上游（可空）；`Lite` 内嵌或 `Full` 独立 `VER` 指回 `TASK` | 含 `LOG-06` 证据、`DOC-07` 证据引用（若开 `MOD-DOCS`） | 上游空填 §3.3 封闭原因码；`approver_ids=["N/A-L1"]`；`REL=null`（`INTERNAL_ONLY \| NO_EXTERNAL_CLIENT`） |
| 内部研发（`L2`/`L3`） | `TASK` → 上游 `REQ`/`ADR`；`VER` → `TASK`；关闭事件 → `VER`+审批 | 独立 `VER`（`PASS`）+ 前置审批事件引用 | `REL=null`（`NO_EXTERNAL_CLIENT \| INTERNAL_ONLY`，后者须对账未进任一 `REL`） |
| 故障修复（`INC`） | `TASK` → `INC`；`VER` → `TASK`；`INC` 闭环追加记录 → `VER` | 独立 `VER`（`PASS`）；重大 `INC` 含 `H-QA`/`OWNER` 签发 | 无对外补丁包时 `REL=null` |
| **未执行取消** | 取消追加记录 → 原 `TASK`（无上游则沿用初始原因码） | **确认人不得为作者本人**（单人显式标注）；对账主干/发版基线未合入 `candidate_version_id` | 无需 `VER`/`REL`（`CANCELLED`），以冻结取消记录与内容摘要满足 `G-01` |
| **执行后撤销** | 撤销追加记录 → 原 `TASK` 与既有 `VER`/审批 | **保留既有 `VER` 与审批原件**，新增撤销/回滚变更与独立验证引用 | 不得覆盖原件，不得以 `CANCELLED` 抹除已生效改动 |
| **完成但不外发（`INTERNAL_ONLY`）** | 同内部研发闭环 | 必须对账全部 `REL` 包清单：**该任务改动未进入任何 `package_hash` 覆盖范围** | `REL=null`（`INTERNAL_ONLY`） |
| **对外交付（`MOD-CLIENT` 启用）** | `REL` → 已冻结闭环 `TASK`/`VER` + 双复核 + 签发 | 直接调用 `01` `DOC-09`/`DOC-13` 单一判定；同 `manifest_hash`/`package_hash`；发包重验哈希与渠道 | **严禁** `REL` 为空；同一发布对象仅允许 `1` 个有效 `REL` |

#### 规则 LOG-05：单向有向无环（DAG）追挂、`REL` 对接与防逃逸对账（所属模块：`MOD-AUDIT`）
- **规则**：每类追溯边规定唯一写入者与**严格单向有向无环（DAG）**方向：`TASK` 启动仅指向已存在上游；`VER` 仅指回已冻结 `TASK` 与实际工程候选；关闭/审批/签发追加记录与 `REL` 仅指向已存在的闭环记录。**严禁（MUST NOT）** 要求已冻结旧单回填未来的 `ver_ids` 或 `downstream_rel`；反向索引一律由活跃区、归档区与 `index/*.jsonl` 自动派生，**严禁（MUST NOT）** 存在自环或替代环。`REL` 对外交付准入直接引用 `01` `DOC-09`/`DOC-13` 单一判定（客户开关与外部接收方不符先阻塞），完整承接 `01` 三条合法路径（含单人 `OWNER` 自写固定自担责任声明，不伪造独立 `PASS`）；同一发布对象仅允许 `1` 个有效 `REL`（替代后旧版只读保留）。`CANCELLED` 与 `INTERNAL_ONLY` **必须（MUST）** 分别与主干/发版基线及 `REL` 交付覆盖范围对账，禁止暗渡陈仓。
- **客观判定标准**：
  1. 合并全区解析边图：断链数、类型错配数、自环数、替代环数及“修改已冻结旧单补写未来引用/反向边”的提交数均为 `0`。
  2. `CANCELLED` 任务若代码已进入主干或发版基线，判定取消无效并阻塞（须补 `VER` 及适用 `REL`）；取消确认人与作者不重复（单人模式显式标注自担责任）。
  3. 标 `INTERNAL_ONLY` 的任务进入任一 `REL` 覆盖范围的数量为 `0`；同一发布对象有效 `REL` 数量严格等于 `1`。
  4. `REL` 结构化引用 `redaction_review_ref`、`accuracy_review_ref`、`delivery_signoff_ref` 与 `dispatch_reverify_hash`，全部绑定同一 `manifest_hash`/`package_hash` 并符合 `DOC-13`（路径 ③ 含固定声明且无伪独立 `PASS`）。
- **反例**：先交接 `TASK` 后回去改写旧 `TASK` 正文补填未来 `ver_ids`；已合入主干却标 `CANCELLED` 逃避 `VER`；将实际发给客户的改动标 `INTERNAL_ONLY` 走包外渠道交付；单人 `OWNER` 自写交付包被误要求凑独立第三方 `PASS`。

---

## 4. 工程候选分离、可信 `VER` 与受控命令治理

#### 规则 LOG-06：工程候选载荷与事后证据分离、可信 `VER` 与放行门禁（所属模块：`CORE`）
- **规则**：
  1. **分离不可变工程候选载荷与事后证据封装**：工程候选仅包含参与执行/构建/发布的完整输入（源代码、接口契约、测试代码、受控命令清单与依赖锁文件），**显式排除**事后审计证据（`VER`、签发记录、派生 `snapshot.md` 与 `index/*.jsonl`）。规范化 **`candidate_content_hash`** 计算范围定义为：**变更路径闭包 + 直接依赖与构建输入清单**的规范化内容摘要（同时绑定 `baseline_version` 与 `contract_version`）。单纯追加 `VER`、审批签发或索引行**永不**使既有工程候选自失效。
  2. **区分“证据入账”与“放行门禁”**：允许将真实失败或阻塞结果（`FAIL` / `BLOCKED`）按冻结证据合法入账留痕；但**放行关单/发布**门禁**仅允许** `verdict == PASS` + `exit_code == 0` + 绑定同一 `candidate_content_hash` / 已签 `baseline_version` / `contract_version` + 独立授权复核通过（**严禁**仅查引用字段非空）。
  3. **有效断言映射与非行为改动**：每条 `VER` 须包含 `assertion_map`（断言 → 输入/观察差异 → `covered_paths` 映射），`assertion_count >= 1` 且排除恒真断言与 `skipped` 用例。纯非行为改动（如纯文档/注释/排版）须使用对应的结构/语法/引用检查命令产出可核验差异结果，不得绕开 `00-glossary.md` `G-06.2`。
  4. **受控环境与日志来源**：`env_id` **必须（MUST）** 命中 `registry/envs.yaml` 受控封闭枚举（禁止自由文本）。`run_source == AUTOMATED_RUNNER` 时日志**必须（MUST）** 带受控运行标识（`run_id`）与环境来源；纯自报日志（`MANUAL_AUXILIARY`）降级为辅助材料，不可单独支撑 `L2/L3` 放行。审计**应当（SHOULD）** 按比例抽查重跑 `VER` 并核对断言数与退出码。
- **客观判定标准**：
  1. 重算候选清单的 `candidate_content_hash` 与 `VER` 记录一致；追加 `VER` 或索引行后重算值保持不变。
  2. 放行门禁检查：`verdict == PASS`、`exit_code == 0`、`log_ref` 可读且 SHA-256 相等、`assertion_count >= 1`、`covered_paths` 覆盖改动核心路径、`candidate_contributors ∩ verifiers = ∅`、`env_id` 命中受控枚举；`FAIL`/`BLOCKED` 记录未被放行门禁采纳。
  3. `AUTOMATED_RUNNER` 记录均附可核验 `run_id`；`MANUAL_AUXILIARY` 日志未单独用于 `L2/L3` 放行。
- **反例**：把 `VER` 文件算进候选哈希导致每次写 `VER` 都自失效；`VER` 为 `BLOCKED` 却因字段非空放行关单；伪造自报测试日志且无 `run_id`、无受控 `env_id`；覆盖列表写 2 个文件却只断言无关逻辑。

#### 规则 LOG-07：受控命令不可变版本、放宽治理与合并失效判定（所属模块：`CORE`）
- **规则**：
  1. **受控命令不可变版本与放宽审批**：`registry/verify-commands.yaml` 每次变更须保存不可变版本标识与摘要（`command_version_hash`）供历史回放；`working_dir` 须与登记适用路径对账（子目录执行须附覆盖等价说明）。凡涉及**命令放宽**（删断言、加忽略标志、缩减检查路径或改为空跑），**必须（MUST）** 附放宽前后的断言对比与到期复审期限。**命令变更审批人不得为随后首个使用该命令出 `PASS` 任务的贡献者**（单人模式放宽须显式标注自担责任）。
  2. **合并后规范化失效判定**：放行前对**实际准备合入/交付的目标候选**重算 `candidate_content_hash` 并比对 `VER` 绑定的摘要、`baseline_version` 与 `contract_version`。**无关路径合并**（变更路径闭包、依赖清单、基线与契约均未变化）豁免重验；业务冲突修改、依赖变化或基线/契约版本变化时，**原 `VER` 自动失效（INVALIDATED）**，必须针对新候选重验并追加新 `VER`。
- **客观判定标准**：
  1. `VER` 的 `command_id` + `command_version_hash` 精确命中历史受控快照，`working_dir` 与登记路径一致。
  2. 放宽类变更含前后断言对比与到期期限，审批人与首个使用该命令出 `PASS` 的任务 `contributors` 交集为空（单人含自担责任声明）。
  3. 无关路径合并未触发误重验；发生冲突修改、依赖或基线/契约变化时，旧 `VER` 未被用于放行。
- **反例**：先提交放宽验证命令再在下一提交由同一审批利益方自验 `PASS`；`working_dir` 缩到空子目录绕过全量检查；基线契约已变但因局部子树哈希未变沿用旧 `VER`。

---

## 5. 冻结、UTC 时间锚、撞号隔离、索引权威与注册表治理

#### 规则 LOG-08：冻结起点、原子归档豁免、逐提交只追加索引与双写权威（所属模块：`MOD-AUDIT`）
- **规则**：
  1. **冻结与实体身份**：除派生视图 `records/snapshot.md` 外，所有历史记录自首次进入共享受控流转、被其他记录引用或用于跨岗位交接起即进入冻结状态。实体存在性与防删除按 **`ID + 内容哈希`** 判定（不死盯原路径）：**允许**字节不变的原子归档迁移（旧路径 → 新路径、内容哈希、归档清单与墓碑同批次核对；墓碑仅作保留占位，不算重复实体）。
  2. **逐提交只追加索引与双写权威（`D-022`）**：`records/index/*.jsonl` 纳入**历史逐提交只追加审计校验**（严禁删改既有历史行，暂不强制人工手算逐行哈希链以保持纯文本可落地）。双写（新冻结记录如 `supersedes` vs. `index/supersession.jsonl`）出现不一致时**一律判 `BLOCKED`**，以**新冻结记录为权威**，索引**仅允许追加更正行**，严禁原地改写旧行。
  3. **禁强推/禁改写历史**：审计历史与快照历史严禁非快进改写或覆盖已登记哈希。
- **客观判定标准**：
  1. 逐历史版本对比：已冻结记录按 `ID + SHA-256` 无内容变更、无未登记删除；合法归档迁移同时具备同批次旧→新路径映射、一致哈希、归档清单与墓碑占位。
  2. `index/*.jsonl` 逐提交检查中删改既有历史行的次数为 `0`；双写冲突未决数为 `0`（已解决者均为新冻结记录权威 + 索引追加更正行）。
- **反例**：把合法字节不变的归档移动误报为“删除”；发现 `supersession.jsonl` 写错后直接编辑修改旧行而不是追加更正行；双写不一致时按对自己有利的一边解释。

#### 规则 LOG-09：真实 UTC 日历、首建时间锚、跨月逾期与受控生成入口（所属模块：`MOD-AUDIT`）
- **规则**：
  1. **真实 UTC 日历与首建时间锚**：`created_at_utc` 必须通过真实公历 UTC 日历校验（拒绝如 `2026-02-31`、`2026-04-31`），ID 中 `<YYYYMM>` 与之严格一致。创建时间**必须（MUST）** 锚定至不可变首建提交/事件（`init_event_ref`），**重基（rebase）不得重定义创建年月**。自报时间与首建事件偏差超过阈值（默认 `24` 小时）须填原因码并标 `backfilled: true` 及原始交接证据引用。`MANUAL_UTC` **仅限无 VCS 纯人工流程**使用，且须由非作者复核人会签确认。
  2. **跨月宽限与逾期保号**：次月 `01`–`07` 日宽限合入必须引用上月初始提交/事件作为证明。**第 8 日及之后**合入的逾期已冻结记录，严禁强行换号破坏旧引用，应走**合法保号对账与审批路径**（由非作者授权主体核验 `init_event_ref` 确认非伪造后保留原号）；**严禁（MUST NOT）** 通过时间倒挂（实际创建晚于宣称年月）冒充跨月旧单。
  3. **受控生成入口与原子条件校验**：放弃对 `<UNIQ>` 随机后缀外观的主观校验，改为要求 ID 由**受控生成入口**（标准 CSPRNG 工具/规程）产出，并执行全量唯一性结果检查。合并前唯一性检查绑定**扫描时的主干头与候选摘要**，采用**原子条件校验更新**（无法原子校验的纯文本/无 VCS 流程须串行重排队列）。
- **客观判定标准**：
  1. 真实日历解析 `100%` 合法；ID `<YYYYMM>` 与 `init_event_ref` 对账一致（偏差超阈值必标 `backfilled: true` 与原因码；`MANUAL_UTC` 必带非作者会签）。
  2. 逾期（次月 8 日+）已冻结记录具备保号对账审批记录；真实时间倒挂数为 `0`。
  3. 生成记录引用受控生成入口版本；合并执行记录绑定扫描基准主干头与原子条件校验通过证据（或串行队列锁），未决碰撞数为 `0`。
- **反例**：`2026-02-31` 通过简单正则；重基后用新提交时间篡改创建年月；在无交接证据下于第 8 天补登倒填上月 `YYYYMM`；仅看后缀像随机就放行而不做原子合并校验。

#### 规则 LOG-10：同路径双冻结撞号隔离与独立签发补偿映射（所属模块：`MOD-AUDIT`）
- **规则**：发生 ID 碰撞时，若仅一方未冻结，仅允许未冻结方换号。若极端情况下双方**均已冻结**（含同路径双冻结），**严禁（MUST NOT）** 原地改写或覆盖任一原件，**必须（MUST）** 按以下流程处置：① 将双方按来源哈希移入受控隔离存储 `records/quarantine/<conflict-id>/<source-hash>.md` 并存可读，保留原路径与原件证据；② 由**与撞号双方均无贡献关系的独立主体**签发补偿映射（单人模式显式标注自担责任），追加写入 `records/index/collisions.jsonl`，字段含冲突 ID、双方来源提交/内容哈希、新分配的两个补偿 ID、**每处受影响历史引用的上下文绑定**及签发引用；③ **包外引用消歧规则**：对已外发/包外文档中的旧歧义 ID，一律以**来源提交/内容哈希**为最终消歧键并发布更正说明。新补偿 ID 须走同一 `LOG-09` 全量唯一性校验；递归撞号按同一规则处置。
- **客观判定标准**：
  1. 隔离存储中双方原件均字节可读且 SHA-256 与撞号前完全相等，零覆盖。
  2. `collisions.jsonl` 映射签发者与撞号双方贡献者交集为空（单人含自担声明）；补偿 ID 通过全局唯一性校验；每处历史受影响引用均完成上下文绑定。
- **反例**：同路径双冻结时覆盖旧文件；由撞号一方自己签发映射把对方降格为废弃；包外旧 ID 无来源哈希消歧键导致无法裁决。

#### 规则 LOG-11：`CORE` 最小注册表、创世锚点、吊销回放与 `SCOPE` 约束（所属模块：`CORE`）
- **规则**：
  1. **创世锚点（打破循环）**：`registry/` 独立于四账目录，随 `CORE` 启用。**首份注册表（创世提交）** 由项目立项记录显式引用并冻结作为创世锚点（防止无旧配置可验或自封最高决策者）；此后的全部变更均**必须（MUST）** 由**变更前旧配置授权**的人类签发，Agent 绝对只读。
  2. **吊销生效与历史回放**：成员吊销（`REVOKED`）的生效时刻以**吊销记录合入/生效时刻**为准（不以自报 `created_at_utc` 判定）。历史签名校验一律按**事件发生时刻的有效名单**回放（保留撤销历史），既不使合法离职者的旧签名失效，也阻断吊销生效后的新越权签发。
  3. **`SCOPE` 互斥路径与 `GLB` 审计约束**：`scopes.yaml` 中的每个业务模块短码**必须（MUST）** 绑定互不重叠的模块路径集；`GLB` 仅限真正跨模块或全局治理项使用，禁止用 `GLB` 笼统替代可归属单一模块的记录（发版前/里程碑关闭前须审计 `GLB` 适用占比与明细）。
- **客观判定标准**：
  1. 首份 `registry/` 存在对应立项记录引用与冻结锚点；后续每次变更均通过旧配置授权校验，Agent 自改次数为 `0`。
  2. 回放对账：事件发生时刻未登记/已吊销主体的新签发数为 `0`；吊销前合法历史签名仍通过回放。
  3. `scopes.yaml` 业务模块路径集两两交集为空；未登记 `actor_id` / `env_id` / `<SCOPE>` 为 `0`；无理由滥用 `GLB` 数为 `0`。
- **反例**：无立项创世锚点自行提交首份名单并自封最高决策者；拿今天已吊销名单倒推判定离职员工去年的合法旧签发为非法；全项目单一模块任务全部写 `GLB`。

---

## 6. 里程碑归档与最小机器可核验清单

#### 规则 LOG-12：里程碑归档边界锁定、独立核验、全量对账与补漏追加（所属模块：`MOD-AUDIT`）
- **规则**：
  1. **成员边界冻结与独立准入**：里程碑开启时**必须（MUST）** 冻结登记成员边界清单（或归档前锁定有效引用图与关闭截点）。归档准入（无活跃在途 `TASK`、无未决阻塞 `INC`、无未关闭 `L3` 或待签发 `REL`）**必须（MUST）** 由**非归档执行者的独立主体**核验并留冻结记录。
  2. **全量对账与外部证据可达性**：以冻结成员全集对账实际归档路径、字节摘要、`ARCHIVE-INDEX.md`（**必须**引用成员清单来源而非仅列文件哈希）、`index/tombstones.jsonl` 及全部关联证据（日志/附件/快照）的可达性；**外部证据不可达即阻塞归档**。
  3. **只读保护与补漏批次**：归档区写入后永久只读。事后发现漏项时，**严禁（MUST NOT）** 修改旧归档目录或旧 `ARCHIVE-INDEX.md`，**必须（MUST）** 以**新唯一批次号**（如 `<milestone>-patch-01`）追加冻结清单与索引。协作 Agent 默认加载跳过 `records/archive/`，但合规审计、追溯、唯一性与撞号扫描**必须（MUST）** 全量覆盖活跃区、全部归档批次与 `index/*.jsonl`。
- **客观判定标准**：
  1. 存在冻结成员来源引用与独立核验准入记录；成员全集与归档文件、墓碑及 `ARCHIVE-INDEX.md` 一一匹配，无漏项、无混入活跃项，证据可达率 `100%`。
  2. 旧归档目录及旧 `ARCHIVE-INDEX.md` 零修改、零删除；补漏均使用新唯一批次号。
  3. 全量扫描日志显式包含活跃区、全部 `archive/` 批次及 `index/*.jsonl`；悬空引用数为 `0`。
- **反例**：执行者自证准入条件并将未决 `INC` 踢出里程碑；只核对 `ARCHIVE-INDEX.md` 内所列文件而漏掉目录中未登记文件；发现漏项后直接改写只读旧归档索引。

### 6.1 最小机器可核验清单（汇总自检表）

| 条款 / 子款 | 所属模块 | 校验对象 | 客观通过条件（二元判定） | 典型失败反例 |
|---|---|---|---|---|
| `LOG-01` | `MOD-AUDIT` | `records/` 固定目录与命名 | 目录物理互斥；一事一文件、文件名含 `id` 且匹配子目录类型 | 多条 ADR 同文件；文件名缺 ID |
| `LOG-02` | `MOD-AUDIT` | `records/snapshot.md` 派生视图 | 由冻结事件确定性重建一致；移除阻塞必有 `unblocked_by`；禁复活已关任务；历史禁强推 | 手改快照删阻塞；并集复活已关任务 |
| `LOG-03.1` | `CORE` | 最小留痕与 `G-08` 前置审批 | 真实 UTC 日历 + `init_event_ref`；`L2/L3` 审批时刻严格早于执行且摘要/域/人数合规 | `2026-02-31`；先写后补 `L2` 审批 |
| `LOG-03.2` | `MOD-AUDIT` | 字段完整性与 `L1` 分层 | `M`/触发 `C` 零缺失；`L1` 区分派生元数据与 3–4 人工字段，一事一记录 | 按日聚合多条小修为单文件 `L1` |
| `LOG-04` | `MOD-AUDIT` | 模板分档与原因码语义 | `Lite L1` 可内嵌、`Full L1` 与 `L2/L3` 必独立；原因码绑定 diff 特征 | `Full L1` 内嵌；`TEST_ONLY` 删改断言 |
| `LOG-05` | `MOD-AUDIT` | DAG 单向边、`REL` 与终态 | 零自环/替代环、零回改冻结旧单；`REL` 调 `01` `DOC-09/13`；`CANCELLED`/`INTERNAL_ONLY` 对账 | 回填未来 `ver_ids`；已合入标取消 |
| `LOG-06` | `CORE` | 候选分离、可信 `VER` 与放行 | 候选排除事后证据；区分入账与放行（仅 `PASS`+`exit_code=0`）；受控 `env_id` 与运行来源 | 写 `VER` 致候选自失效；`BLOCKED` 放行 |
| `LOG-07` | `CORE` | 命令版本、放宽审批与失效 | 不可变命令摘要；放宽附对比与复审期且审批利益回避；无关路径豁免、冲突/基线变重验 | 同利益方改命令自验；基线变未重验 |
| `LOG-08` | `MOD-AUDIT` | 冻结身份、只追加索引与双写 | 按 `ID+哈希` 判存（允许原子归档迁移）；索引逐提交只追加；双写冲突 `BLOCKED` 新记录权威 | 合法迁移误判删除；手改索引旧行 |
| `LOG-09` | `MOD-AUDIT` | UTC、时间锚、逾期与原子校验 | 真实日历 + 首建锚（重基不改年月）；`MANUAL_UTC` 限无 VCS 且会签；逾期保号审批；原子校验 | 重基改年月；无原子锁强合 |
| `LOG-10` | `MOD-AUDIT` | 撞号隔离与独立补偿映射 | 同路径双冻结按来源哈希隔离并存；独立主体签发映射+上下文绑定+包外哈希消歧 | 撞号覆盖原件；当事方自签映射 |
| `LOG-11` | `CORE` | 最小注册表、创世与吊销回放 | 立项创世锚 + 旧配置审批；按事件时刻名单回放吊销；`SCOPE` 互斥路径集与 `GLB` 审计 | 无创世锚自封决策者；滥用 `GLB` |
| `LOG-12` | `MOD-AUDIT` | 归档边界、全量对账与补漏 | 冻结成员边界 + 独立核验准入；对账全集与证据可达率 100%；补漏新批次只追加 | 执行者自证归档；改写旧只读归档 |

### 6.2 规范性表格义务与子款映射（自检闭合）

| 表格位置 | 强制义务摘要 | 绑定条款 / 子款 |
|---|---|---|
| §1.2 Profile 生效边界与子款激活矩阵 | `CORE-only` / `Lite` / `Full` / `REL-only` 逐子款激活、基线划断、`01` 引用边界 | `00-glossary` `G-10.3`/`G-10.4`/`G-10.5`、`LOG-01`–`LOG-12` |
| §3.1 `Profile × 风险` 唯一通过路径表 | `Lite L1` 内嵌、`Full L1` 独立、`L2/L3` 独立与 `N/A-L1` | `LOG-03.2`、`LOG-04`、`LOG-06` |
| §3.2 最小必填字段矩阵 | 7 类记录元数据、`G-08` 前置审批契约、`REL` 结构化交付字段与 `L1` 分层 | `LOG-03.1`、`LOG-03.2`、`LOG-05` |
| §3.4 追溯 DAG 与终态细分矩阵 | 单向边、未执行取消、执行后撤销、`INTERNAL_ONLY` 与对外 `REL` | `LOG-05` |
| §6.1 最小机器可核验清单 | 全部条款与子款单模块归属、二元判定条件与典型反例 | `LOG-01`–`LOG-12` |
