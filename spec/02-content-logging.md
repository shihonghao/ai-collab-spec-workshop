# 02 - 内容记录与追溯规范

- **规范版本**：`v1.0-draft`（草案期状态；正式合入前仓库生效版本口径见 §1.1）
- **依赖上位规范**：`spec/00-glossary.md`（`v1.0-rc`）、`spec/01-project-docs.md`（`v1.0-draft`）
- **上位依据**：`workbench/decisions.md`（`D-001`–`D-003`、`D-008`–`D-010`、`D-017`–`D-021`）
- **约束关系**：本规范为 `00-glossary.md` 的记录与审计子规范，仅收紧细则、不放宽任何总纲下限；规范性关键词（**必须** / **严禁** / **应当** / **可以**）、禁用模糊词清单、生命周期 Profile（`P1-Explore` / `P2-Dev` / `P3-Release` / `P2-Maint` / `P3-Maint`）、8 岗位枚举（`A-PM | A-BA | A-Arch | A-Dev | A-QA | A-Review | A-UIUX | A-OPS`）、人类四域（`H-PO | H-TL | H-QA | H-Delivery`）以及单人唯一人类标识 `OWNER` 均严格沿用 `00-glossary.md` 与 `01-project-docs.md`。
- **等效判定说明**：凡本规范涉及“检查脚本返回非零退出码”或“自动扫描”之处，在纯人工流程中均采用等效二元判定：复核人须在受控核验记录中逐项填写 `PASS` / `BLOCKED` 结论及具体未通过项；任一必查项为 `BLOCKED` 或缺失记录即阻断合入/发布。
- **职责边界**：本规范仅定义四账目录结构、字段契约、验证证据可信度、冻结替代、撞号消歧、受控注册表与里程碑归档；多 Agent 并发写域调度、连续返工熔断阈值与异常恢复状态机由 `03-multi-agent-collab.md` 承担，本规范不越界定义。

---

## 1. 适用范围、规范版本与模块激活条件

### 1.1 规范版本口径与依赖边界

每条受控记录**必须（MUST）** 标注首次创建时仓库生效的 `spec_version`（以当次生效的 `00-glossary.md` 及本规范声明版本为准）。**原记录创建版本**与**本次候选适用版本**分离判定：已冻结历史记录的 `spec_version` **严禁（MUST NOT）** 原地回改；重开、返修或升版后未完成的改动**必须（MUST）** 追加新核验记录并绑定当次生效版本。

本规范覆盖两层能力：
- **`CORE`（不可裁剪内核）**：最小留痕底线、执行主体与责任归属标识、可信验证证据（`VER`）与合并失效重验、三类受控注册表授权维护与防篡改。
- **`MOD-AUDIT`（可插拔审计模块）**：按生命周期 Profile 分为轻量级 `MOD-AUDIT(Lite)` 与全量 `MOD-AUDIT(Full)`，覆盖四账“一事一文件”目录布局、状态快照物理隔离、轻/重模板、端到端双向追溯、冻结替代、防并发 ID 校验、双冻结撞号消歧与里程碑归档。

### 1.2 Profile × 环境开关生效边界矩阵

严格对齐 `00-glossary.md` §2.2 封闭映射表与 `G-10.4`：

| Profile | 适用阶段 | `CORE`（最小留痕 / `VER` / 注册表） | `MOD-AUDIT` 档位 | `MOD-CLIENT` 联动边界 |
|---|---|---|---|---|
| `P1-Explore` | 概念验证与原型探索；命中硬退出条件须先升档 | 强制 | 可选（未开启时不强求四账分目录） | 若合法升档并实际对外交付，强制联动 `MOD-AUDIT` 的 `REL` 语法、冻结与双向引用子能力 |
| `P2-Dev` | 正式迭代开发与内部联调 | 强制 | 强制 **`MOD-AUDIT(Lite)`**：启用固定目录与“一事一文件”、`L1` 轻量内嵌模板、`L2/L3` 独立记录、ID 校验与基础追溯 | 若实际对外交付，强制联动 `REL` 子能力 |
| `P3-Release` | 正式发版、客户验收与交付 | 强制 | 强制 **`MOD-AUDIT(Full)`**：全量独立 `TASK`/`VER` 记录、全量双向追溯、里程碑归档与全量合并审计扫描 | 若实际对外交付，强制联动 `REL` 子能力 |
| `P2-Maint` | 源自 `P2-Dev` 的线上维护与缺陷修复 | 强制 | 强制 **`MOD-AUDIT(Lite)`**（继承 `P2` 审计强度） | 若实际对外交付，强制联动 `REL` 子能力 |
| `P3-Maint` | 源自 `P3-Release` 的线上维护与客户发版 | 强制 | 强制 **`MOD-AUDIT(Full)`**（继承 `P3` 审计强度） | 若实际对外交付，强制联动 `REL` 子能力 |

> **统一判定说明**：
> - `has_external_client = 无` 的纯内部研发项目，不得要求不存在的 `REL` 阻塞任务关闭；`has_external_client = 有` 时的内部任务或取消任务同样走内部闭环，**严禁（MUST NOT）** 伪造 `REL`。
> - `human_mode = 单人` 模式下，唯一人类标识为 `OWNER`（`actor_type = HUMAN`），可独立验收 Agent 产出，但仍**严禁（MUST NOT）** 自审本人编写内容。

---

## 2. 四账目录布局与“一事一文件”结构

### 2.1 推荐固定目录布局

启用 `MOD-AUDIT` 时，项目仓库采用如下固定目录结构（与 `docs/agent/`、`docs/dev/`、`docs/client/`、源码/契约目录及 `sandbox_paths` 物理严格互斥）：

```text
records/
├── snapshot.md                 # 当前状态快照（唯一允许覆盖更新）
├── adr/                        # 决策记录账（一事一文件：<ADR-ID>.md）
├── req/                        # 需求规格台账（一事一文件：<REQ-ID>.md）
├── task/                       # 任务交接单（一事一文件：<TASK-ID>.md；L1 内嵌 VER 同文件）
├── ver/                        # 独立验证证据单（一事一文件：<VER-ID>.md）
├── inc/                        # 故障与返工复盘单（一事一文件：<INC-ID>.md）
├── rel/                        # 客户发版权威台账（一事一文件：<REL-ID>.md）
├── index/                      # 追加式不可变索引（替代关系、墓碑、撞号隔离与补偿映射）
│   ├── supersession.jsonl      # 替代关系追加索引
│   ├── tombstones.jsonl        # 归档/废弃 ID 墓碑索引（永不释放重用）
│   └── collisions.jsonl        # 极端双冻结撞号隔离与补偿映射记录
├── registry/                   # 受控注册表（仅授权人类维护并留冻结记录）
│   ├── actors.yaml             # actor_id 唯一注册表
│   ├── humans.yaml             # 受控自然人、责任域与最高决策者名单
│   ├── scopes.yaml             # <SCOPE> 模块短码注册表
│   └── verify-commands.yaml    # 受控验证命令清单
└── archive/
    └── <milestone>/            # 里程碑归档只读目录（保留原相对子目录结构）
        └── ARCHIVE-INDEX.md    # 只读归档清单与文件哈希摘要
```

#### 规则 LOG-01：固定四账目录布局与“一事一文件”命名（所属模块：`MOD-AUDIT`）
- **规则**：启用 `MOD-AUDIT` 时，四账历史记录**必须（MUST）** 按实体类型分目录存放于 `records/` 下对应子目录（`adr/`、`req/`、`task/`、`ver/`、`inc/`、`rel/`），且每条正式记录**必须（MUST）** 独立为一个文件（“一事一文件”），文件名**必须（MUST）** 包含该记录自身的唯一追溯 ID（推荐 `<ID>.md`），**严禁（MUST NOT）** 将多条独立历史记录合并写入单一共享流水文件。
- **客观判定标准**：
  1. `records/` 与 `docs/agent/`、`docs/dev/`、`docs/client/`、技术真相源目录及 `sandbox_paths` 物理路径无重叠、无嵌套、无跨目录别名/链接共享。
  2. 除 `snapshot.md`、`index/*.jsonl` 与 `registry/*.yaml` 外，`adr/`、`req/`、`task/`、`ver/`、`inc/`、`rel/`（含 `archive/<milestone>/` 同名子目录）下每个记录文件仅包含 `1` 个主键 `id`，且文件名中包含该 `id` 字符串，前缀与所在子目录类型一致（如 `adr/` 内前缀必为 `ADR`）。
  3. 同一子目录内不同文件的主键 `id` 不重复。
- **反例**：将多条 `ADR` 全部追加写进单个 `docs/adr-log.md` 造成多分支合并冲突；把 `TASK` 单放进 `records/ver/` 目录；文件名写 `update.md` 未含追溯 ID。

#### 规则 LOG-02：状态快照物理隔离、可覆盖边界与更新触发时机（所属模块：`MOD-AUDIT`）
- **规则**：`records/snapshot.md` 是四账体系中**唯一允许原地覆盖更新**的总览文件，与所有只追加历史事实账物理隔离。**更新触发时机固定为以下 4 类事件**：① 任务新建或状态跃迁（待办 / 进行中 / 阻塞 / 待验 / 关闭 / 取消）；② 发生跨岗位交接；③ 发生阻塞挂起或解除阻塞；④ 里程碑归档完成。`snapshot.md` **必须（MUST）** 仅保存当前活跃任务指针、阻塞项 ID、最新里程碑指针与待办交接列表，**严禁（MUST NOT）** 作为决策理由、验证结论、审批签发或替代关系的唯一存储位置。
- **客观判定标准**：
  1. 除 `records/snapshot.md` 外，任何冻结后的历史记录文件均无原地覆盖提交。
  2. 上述 4 类事件发生并进入受控分支的提交集合中，关联的 `snapshot.md` 已更新其 `updated_at_utc` 与对应活跃指针；若因并发分支修改 `snapshot.md` 产生冲突，冲突解决后须保留双方活跃任务指针与阻塞项，丢项数为 `0`。
  3. 检查 `snapshot.md` 引用的每一个 `id` 均可在活跃区或归档区真实解析，且替代关系均能在 `records/index/supersession.jsonl` 与新冻结记录中独立查得。
- **反例**：把某个 `ADR` 被否决的原因仅写在 `snapshot.md` 而不建独立 `ADR`；把替代关系仅改写于 `snapshot.md` 下次覆盖时丢失；仅等发版日才更新 `snapshot.md` 导致跨岗位交接期间指针失真。

---

## 3. 轻/重两套记录模板与最小必填字段契约

### 3.1 最小必填字段矩阵（绑定 `LOG-03`）

图例：`M` = 必填非空；`C` = 条件必填；`N` = 允许空值但须填显式标识/原因码；`—` = 不适用。

| 字段名 | 说明 / 格式约束 | `ADR` | `REQ` | `TASK` (L1 内嵌) | `TASK` (L2/L3 独立) | `VER` (独立) | `INC` | `REL` |
|---|---|---|---|---|---|---|---|---|
| `id` | 符合 `00-glossary` §7.2 正则 | `M` | `M` | `M`（含内嵌 `ver_id`） | `M` | `M` | `M` | `M` |
| `type` | `ADR \| REQ \| TASK \| VER \| INC \| REL` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `spec_version` | 创建时仓库生效规范版本 | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `created_at_utc` | RFC 3339 UTC 时间戳（末尾 `Z`） | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `time_source` | 时间来源封闭枚举（`VCS_COMMIT \| CI_RUNNER \| MANUAL_UTC`） | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `actor_type` | `HUMAN \| AGENT` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `actor_id` | 命中 `registry/actors.yaml` | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `owner_id` | 人类责任归属人（`H-*` 或单人 `OWNER`） | `M` | `M` | `M` | `M` | `M` | `M` | `M` |
| `record_owner` | 唯一记录负责人 | `—` | `—` | `—` | `—` | `—` | `M` | `—` |
| `consolidation_owner` | 唯一整包负责人（默认并入 `contributors`） | `—` | `—` | `—` | `—` | `—` | `—` | `M` |
| `risk_level` | `L1 \| L2 \| L3` | `M` | `M` | `M`（固定 `L1`） | `M`（`L2\|L3`） | `C`（关联任务） | `M` | `M`（固定 `L3`） |
| `contributors` | 实质贡献者 `actor_id` 非空数组 | `M` | `M` | `M` | `M` | `—` | `M` | `M` |
| `verifiers` | 独立核验/验证者 `actor_id` 数组（与 `contributors` 无交集） | `C` | `C` | `M` | `C`（引 `VER`） | `M` | `C`（重大必含） | `M` |
| `approver_ids` | 审批主体数组；`L1` 显式填 `["N/A-L1"]` | `C` | `C` | `N`（`["N/A-L1"]`） | `M` | `—` | `C`（重大必含） | `M` |
| `upstream_ids` | 上游记录 ID 数组；L1 极小改动可空 | `C` | `N` | `N`（空须填 `empty_reason`） | `M` | `M`（被验 `TASK`/`INC`） | `C` | `M` |
| `empty_reason` | 上游/下游为空时的封闭原因码 | `C` | `C` | `C` | `C` | `—` | `C` | `—` |
| `target_hash` / `package_hash` | 被批/被验提交树哈希或交付包哈希 | `C` | `C` | `M` | `M` | `M` | `C` | `M`（`package_hash`） |
| `baseline_version` | 业务验收基线版本引用 | `C` | `M` | `M` | `M` | `M` | `C` | `M` |
| `contract_version` | 接口契约版本引用（无接口项目填 `N/A-NO-API`） | `C` | `C` | `M` | `M` | `M` | `C` | `M` |
| `verdict` | `PASS \| BLOCKED \| CANCELLED` | `—` | `—` | `M` | `M` | `M` | `C` | `M` |
| `supersedes` | 替代的旧记录 ID 数组（无则省略） | `C` | `C` | `C` | `C` | `C` | `C` | `C` |

> **关键对齐说明**：
> - `L1` 任务与 `00-glossary.md` `G-08.1` / `D-019` 严格一致：`approver_ids` **必须（MUST）** 显式填 `["N/A-L1"]`，不得留空或填入冒充人类的 Agent ID。
> - `单人` 模式下唯一人类填写 `OWNER`（`actor_type = HUMAN`），不得套用 `A-` 岗位或 `H-` 多人域代号。

#### 规则 LOG-03：最小必填字段契约与版本绑定（所属模块按子款归属：`LOG-03.1` 归 `CORE`，`LOG-03.2` 归 `MOD-AUDIT`）
- **规则**：
  - **LOG-03.1（`CORE`｜最小留痕底线）**：任何档位下的受控关闭或签发记录**必须（MUST）** 包含 `spec_version`、`created_at_utc`（UTC 格式）、`time_source`、`actor_type`、`actor_id`、`owner_id`、`contributors` 及对应的目标内容哈希，**严禁（MUST NOT）** 使用本地无时区时间字符串或省略责任归属人。
  - **LOG-03.2（`MOD-AUDIT`｜类型字段完整性）**：启用 `MOD-AUDIT` 时，所有记录文件**必须（MUST）** 按 §3.1 矩阵完整提供该实体类型的全部 `M` 项必填字段及满足触发条件的 `C` 项字段；`N` 项为空时**必须（MUST）** 填写合法显式标识（如 `["N/A-L1"]`）或封闭原因码。
- **客观判定标准**：
  1. 解析记录头元数据（YAML Frontmatter 或结构化键值对）：`spec_version` 与首次提交时仓库版本一致；`created_at_utc` 匹配 RFC 3339 UTC 正则 `\A20[0-9]{2}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9]Z\z`；`time_source` 命中封闭枚举。
  2. 对比 §3.1 矩阵，缺失任一 `M` 项或已触发 `C` 项的记录数为 `0`；`L1` 的 `approver_ids` 严格等于 `["N/A-L1"]`；`L2/L3` 及 `REL` 不含 `N/A-L1`。
- **反例**：`created_at_utc` 写成 `"2026/12/17 17:30"`（无 UTC 标记与时间来源）；`L1` 将 `approver_ids` 留空；`INC` 缺失 `record_owner`。

### 3.2 轻/重两套记录模板与封闭原因码（绑定 `LOG-04`）

**封闭原因码枚举（`empty_reason`）**：
- 上游可空（仅 `L1` 极小改动）：`TYPO_ONLY`（纯错别字/标点修正）、`INTERNAL_REFACTOR`（无行为变化内部重构）、`TEST_ONLY`（仅增补测试）、`COMMENT_ONLY`（仅注释调整）。
- 下游 `REL` 可空：`NO_EXTERNAL_CLIENT`（无外部客户项目）、`INTERNAL_ONLY`（有客户项目中的内部任务）。
- 无 `VER`/`REL` 合法终态：`CANCELLED`（已取消或未发布任务）。

#### 模板 A：L1 轻量内嵌模板（`MOD-AUDIT(Lite)` / `L1` 任务，单文件 `records/task/<TASK-ID>.md` 内嵌 `VER`）

```yaml
---
id: TASK-<SCOPE>-<YYYYMM>-<UNIQ>
type: TASK
spec_version: v1.0-draft
created_at_utc: 2026-12-17T08:00:00Z
time_source: VCS_COMMIT
actor_type: AGENT
actor_id: <registered-actor-id>
owner_id: <H-TL | OWNER>
risk_level: L1
contributors: [<registered-actor-id>]
approver_ids: ["N/A-L1"]
upstream_ids: []
empty_reason: TYPO_ONLY          # 若 upstream_ids 为空则必填封闭枚举
downstream_rel: null
rel_empty_reason: INTERNAL_ONLY  # NO_EXTERNAL_CLIENT | INTERNAL_ONLY
target_hash: <git-tree-or-commit-sha>
baseline_version: <baseline-id-or-tag>
contract_version: <contract-version-or-N/A-NO-API>
embedded_ver:
  ver_id: VER-<SCOPE>-<YYYYMM>-<UNIQ>
  verifiers: [<independent-verifier-id>]
  command_id: <id-in-verify-commands.yaml>
  working_dir: <repo-relative-path>
  env_id: <env-identifier>
  exit_code: 0
  assertion_count: 1
  assertion_summary: "<有效行为断言摘要>"
  log_ref: "<日志文件路径与sha256>"
  verdict: PASS
verdict: PASS
---
## 改动摘要与回滚命令
- 目标与写域：
- 文档同步或 L1 无影响声明（含自动 diff 路径列表）：
- 回滚命令：
```

#### 模板 B：L2/L3 完整独立模板（`MOD-AUDIT(Full)` 及所有 `L2/L3` 任务，独立 `TASK` 与独立 `VER` 文件）

独立任务单 `records/task/<TASK-ID>.md`：
```yaml
---
id: TASK-<SCOPE>-<YYYYMM>-<UNIQ>
type: TASK
spec_version: v1.0-draft
created_at_utc: 2026-12-17T08:00:00Z
time_source: VCS_COMMIT
actor_type: AGENT
actor_id: <registered-actor-id>
owner_id: <H-TL | OWNER>
risk_level: L2                   # L2 | L3
human_domains: [<H-TL>]          # 跨域列全部受影响域
contributors: [<registered-actor-id>]
approver_ids: [<authorized-human-id>]
approved_content_hash: <git-tree-or-commit-sha>
approved_at_utc: 2026-12-17T07:55:00Z
upstream_ids: [REQ-<SCOPE>-<YYYYMM>-<UNIQ>]
ver_ids: [VER-<SCOPE>-<YYYYMM>-<UNIQ>]
downstream_rel: null             # 有对外交付填 REL-...，否则 null
rel_empty_reason: INTERNAL_ONLY  # 无 REL 时必填
target_hash: <git-tree-or-commit-sha>
baseline_version: <baseline-id-or-tag>
contract_version: <contract-version-or-N/A-NO-API>
verdict: PASS
---
## 目标、写域隔离边界与风险说明
## 交付物与文档同步清单
## 审批与签发引用
```

独立验证证据单 `records/ver/<VER-ID>.md`：
```yaml
---
id: VER-<SCOPE>-<YYYYMM>-<UNIQ>
type: VER
spec_version: v1.0-draft
created_at_utc: 2026-12-17T08:10:00Z
time_source: CI_RUNNER
actor_type: AGENT
actor_id: <independent-verifier-id>
owner_id: <H-QA | OWNER>
upstream_ids: [TASK-<SCOPE>-<YYYYMM>-<UNIQ>]
verifiers: [<independent-verifier-id>]
target_hash: <git-tree-or-commit-sha>
tree_hash: <git-tree-sha>
baseline_version: <baseline-id-or-tag>
contract_version: <contract-version-or-N/A-NO-API>
command_id: <id-in-verify-commands.yaml>
command_exec: "<实际执行命令>"
working_dir: <repo-relative-path>
env_id: <env-identifier>
exit_code: 0
assertion_count: 3
covered_paths: [<modified-path>]
log_ref: "<原始输出存储路径>"
log_sha256: <sha256>
verdict: PASS
---
## 有效断言清单与覆盖说明
## 原始输出摘要
```

#### 规则 LOG-04：轻/重模板分档适用与封闭原因码（所属模块：`MOD-AUDIT`）
- **规则**：仅 `L1` 任务**可以（MAY）** 使用模板 A（单文件内嵌 `TASK`+`VER`）；所有 `L2`/`L3` 任务以及 `P3-Release` / `P3-Maint` 下的非 `L1` 变更**必须（MUST）** 使用模板 B，分别生成独立的 `TASK` 文件与 `VER` 文件。当 `upstream_ids` 或 `downstream_rel` 为空时，**必须（MUST）** 填入本节封闭原因码枚举之一，**严禁（MUST NOT）** 自创未登记原因码。
- **客观判定标准**：
  1. `risk_level ∈ {L2, L3}` 的记录中，使用内嵌 `embedded_ver` 代替独立 `records/ver/<VER-ID>.md` 的数量为 `0`。
  2. 所有内嵌 `ver_id` 同样遵循 `00-glossary.md` §7.2 正则与全局唯一性校验。
  3. 所有 `empty_reason` 与 `rel_empty_reason` 命中封闭枚举比率为 `100%`。
- **反例**：`L2` 架构调整使用模板 A 把 `VER` 内嵌进 `TASK` 单敷衍了事；上游留空自创原因码 `"QUICK_FIX"`。

### 3.3 追溯链必填边矩阵与反向索引派生（绑定 `LOG-05`）

| 任务类型 / 终态 | 必填上游边 | 必填执行/证据边 | 必填下游边 | 合法空项与封闭原因码 |
|---|---|---|---|---|
| 内部小修（`L1`） | `REQ`/`ADR`/`INC` 其一；极小改动可空 | 模板 A 内嵌 `TASK`+`VER`（`PASS`） | 同步文档或经独立核验的无影响声明 | 上游空填 `TYPO_ONLY \| INTERNAL_REFACTOR \| TEST_ONLY \| COMMENT_ONLY`；`approver_ids=["N/A-L1"]`；`REL=null`（`INTERNAL_ONLY \| NO_EXTERNAL_CLIENT`） |
| 内部研发（`L2`/`L3`，无对外交付） | `REQ` 与/或 `ADR` | 独立 `TASK` → 独立 `VER`（`PASS`）+ 授权签发 | `snapshot.md` 指针更新 | `REL=null`（`NO_EXTERNAL_CLIENT` 或 `INTERNAL_ONLY`） |
| 故障修复（`INC` 闭环） | 关联 `INC`（及原缺陷上游） | 独立 `TASK` → 独立 `VER`（`PASS`）；重大 `INC` 须含 `H-QA`（或 `OWNER`）签发 | `INC` 闭环追加记录与 `snapshot.md` | 若无对外补丁包，`REL=null`（`INTERNAL_ONLY \| NO_EXTERNAL_CLIENT`） |
| 取消 / 未发布任务 | 原上游单据 | 取消说明 + `owner_id` 确认 | 归档关闭记录 | 不要求 `VER` 与 `REL`（原因码 `CANCELLED`） |
| 对外交付（`MOD-CLIENT` 启用） | 冻结基线 `REQ`/`ADR` | 独立 `TASK` → 独立 `VER`（`PASS`）+ 脱敏/准确性双复核（`PASS`） | `REL`（绑定 `package_hash` 与交付签发） | **不允许** `REL` 为空 |

#### 规则 LOG-05：权威单向边、分路径闭环与派生反向索引（所属模块：`MOD-AUDIT`）
- **规则**：每条追溯边以**新记录指向旧记录的字段**（如 `upstream_ids`、`ver_ids`、`supersedes`）为唯一权威定义。反向引用关系（如“某 `REQ` 被哪些 `TASK` 实现”“某 `ADR` 被哪条新 `ADR` 替代”）**必须（MUST）** 由审计或构建工具从活跃区、归档区与 `index/*.jsonl` 自动派生生成；**严禁（MUST NOT）** 为了补充反向链接而原地编辑已冻结的旧记录原件。有对外交付路径外的所有合法终态（内部任务、无客户项目、取消任务）按上表闭环，**严禁（MUST NOT）** 伪造假 `REL`。
- **客观判定标准**：
  1. 合并扫描活跃区、归档区与不可变索引解析上表全部必填边：断链数（指向不存在 ID）、类型错配数与非法空边数为 `0`。
  2. 为增加反向引用而修改已冻结原记录文件的提交数为 `0`。
  3. 仅在接收方属于受控团队名单之外且任务未取消时存在 `REL` 记录；伪造 `REL` 数为 `0`。
- **反例**：新建 `TASK` 后回去修改已冻结 `REQ` 正文加一行“已由 TASK-xxx 实现”；无外部客户项目为凑满链路造一条假 `REL`。

---

## 4. 可信验证证据（`VER`）与合并失效规则

#### 规则 LOG-06：可信验证证据（`VER`）最小结构与有效断言下限（所属模块：`CORE`）
- **规则**：涉及代码改动、契约变更、缺陷修复或发布的每一条 `VER`（含 `L1` 内嵌 `VER`），**必须（MUST）** 包含：① 被验提交哈希与树哈希（`target_hash` + `tree_hash`）；② `baseline_version` 与 `contract_version`；③ 受控验证命令标识（`command_id`）、执行工作目录（`working_dir`）与环境标识（`env_id`）；④ 退出码（`exit_code`）、有效断言数（`assertion_count`）、覆盖路径（`covered_paths`）与断言摘要；⑤ 原始输出日志引用与摘要（`log_ref` + `log_sha256`）。**退出码为 `0` 仅是必要条件（单独不足以判定通过）**：涉及行为验证的 `VER` 有效断言计数下限为 **`assertion_count >= 1`**，且至少包含 `1` 条覆盖被改路径真实行为的非恒真断言（**严禁**只 `import` 不断言、恒真断言如 `assert True` 或仅执行 `echo ok` / `true`）。`A-OPS` 原始运行日志不替代独立 `VER`。
- **客观判定标准**：
  1. `VER` 全部必填字段非空，`log_ref` 可读且实际文件 SHA-256 与 `log_sha256` 字节相等。
  2. `exit_code == 0`、`assertion_count >= 1`、`covered_paths` 覆盖本次变更的核心文件路径（非空且与 diff 对账一致）。
  3. 独立核验主体（与 `contributors` 无交集）确认测试含非恒真行为断言，非空壳命令或跳过测试（`skipped` 不计入 `assertion_count`）。
- **反例**：`VER` 只贴一句“本地跑过了”无命令与日志摘要；运行 `true` 命令得 `exit_code = 0` 且 `assertion_count = 0`；测试全部标记为 `skip` 仍记 `PASS`。

#### 规则 LOG-07：受控验证命令清单维护与合并后哈希失效重验（所属模块：`CORE`）
- **规则**：
  1. **受控验证命令清单（`records/registry/verify-commands.yaml`）**：每条正式验证命令须预先登记 `command_id`、命令正文、适用路径/模块、工作目录、预期断言类型与变更审批人。新增或放宽验证命令（含移除断言、追加忽略标志或改成空操作）**必须（MUST）** 走变更审批（`多人` 模式按 `L2/L3` 经 `H-QA`/`H-TL` 签发；`单人` 模式由 `OWNER` 签发），**严禁（MUST NOT）** 由被测代码同一提交私自修改并同步用于自验通过。
  2. **合并后树哈希不一致自动失效**：主干合入、变基（rebase）、挑选提交（cherry-pick）或解决冲突后，若最终目标树哈希（`tree_hash`）与原 `VER` 绑定的被验 `tree_hash` 不一致，**原 `VER` 自动失效（INVALIDATED）**，**必须（MUST）** 基于最新主干树哈希重新执行验证并追加新 `VER` 记录后方可放行关闭或发布。
- **客观判定标准**：
  1. `VER` 引用的 `command_id` 命中 `registry/verify-commands.yaml` 当前受控版本，且实际执行命令与登记命令匹配；修改 `verify-commands.yaml` 的提交与使用该命令出 `PASS` 的被测提交分离且含授权审批引用。
  2. 合并门禁对比“合并后最新树哈希”与 `VER.tree_hash`：二者不一致时自动阻断关单/发布，且旧 `VER` 仍保留原样不被覆盖。
- **反例**：开发在同一个 PR 中把测试命令改为 仅收集用例不执行断言的空跑参数并出具 `PASS`；解决合并冲突修改了业务文件后仍沿用冲突前的旧 `VER` 直接发版。

---

## 5. 冻结、替代、撞号消歧与受控注册表治理

#### 规则 LOG-08：共享冻结起点、禁强推与追加替代留痕（所属模块：`MOD-AUDIT`）
- **规则**：除 `records/snapshot.md` 外，所有历史记录自**首次进入共享分支/受控流转、首次被其他记录引用、或首次用于跨岗位交接**三者中**最早发生**的时刻起即进入冻结状态（`Append-Only`），**严禁（MUST NOT）** 原地改写或删除正文。后续产生的验收结论、审批签发与替代关系**必须（MUST）** 通过追加新记录（含 `supersedes: [<旧ID>]`）并在 `records/index/supersession.jsonl` 追加一行不可变索引挂载。审计历史所在分支**严禁（MUST NOT）** 执行强制推送覆盖历史（`G-10.1` 单次确认亦不得用于覆盖审计记录分支）。
- **客观判定标准**：
  1. 对比冻结起点提交与当前提交，所有已冻结记录原文件的 SHA-256 哈希变化数与删除数均为 `0`。
  2. 替代关系同时存在于新冻结记录的 `supersedes` 字段与 `records/index/supersession.jsonl`（每行含 `old_id`、`new_id`、`recorded_at_utc`、`actor_id`）。
  3. 审计分支历史校验无非快进改写记录。
- **反例**：把已交给 `A-QA` 的 `TASK` 单原地重写需求目标；推翻旧 `ADR` 时直接覆盖旧文件状态为“已废弃”；对审计分支执行强推清理历史记录。

#### 规则 LOG-09：追溯 ID 的 UTC 年月基准、密码学随机源与合入竞态锁（所属模块：`MOD-AUDIT`）
- **规则**：追溯 ID 严格遵循 `00-glossary.md` §7.2 格式 `\A(REQ|ADR|TASK|VER|INC|REL)-[A-Z][A-Z0-9]{1,7}-(20[0-9]{2})(0[1-9]|1[0-2])-[0-9A-F]{6}\z`，并补充以下防并发落地规则（收口 `DOT-R2-12`）：
  1. **UTC 年月基准与跨月宽限**：`<YYYYMM>` **必须（MUST）** 取记录创建时刻的 **UTC 年月**（与头部 `created_at_utc` 严格一致），**严禁**使用本地非 UTC 时区导致跨日跨月错位。当分支创建与合入横跨 UTC 月界时，允许合入日期处于 `<YYYYMM>` 次月 `01`–`07` 日内（以记录 `created_at_utc` 为准，不强制因跨月合入改号）。
  2. **密码学安全随机源（CSPRNG）**：`<UNIQ>` 6 位大写十六进制后缀**必须（MUST）** 由操作系统或标准库提供的密码学安全随机源生成，**严禁（MUST NOT）** 使用固定种子、递增计数、时间戳截断或可预测伪随机序列。
  3. **多分支合入竞态锁与重扫**：候选分支合并前，**必须（MUST）** 对“最新主干 + 候选合并树”（合并扫描活跃区、归档区、`index/tombstones.jsonl` 及正文形似 ID 引用串）执行全局唯一性校验；若校验完成至合入执行期间主干头提交发生移动，**必须（MUST）** 立即中止本次合入并在新主干上重跑唯一性校验（乐观锁语义）。
- **客观判定标准**：
  1. 所有记录 ID 整串匹配严格正则，且 ID 中的 `<YYYYMM>` 与记录 `created_at_utc` 的 UTC 年月完全相等；跨月合入宽限期外无异常时间倒挂。
  2. 同一批量创建批次或同秒内生成的 `<UNIQ>` 后缀无递增/等差规律且无重复；ID 生成工具代码/规程明确调用 CSPRNG。
  3. 合并前日志显示校验基准主干提交 SHA 与实际合并父提交 SHA 完全相等，全局碰撞数为 `0`。
- **反例**：本地时区 `UTC-8` 在 12 月 31 日晚建单写成 `202612` 而 `created_at_utc` 为 `2027-01-01T02:00:00Z`；使用 `000001`、`000002` 伪随机后缀；主干被他人推进后未重跑唯一性校验直接强合。

#### 规则 LOG-10：极端双冻结撞号的冲突隔离与补偿映射消歧（所属模块：`MOD-AUDIT`）
- **规则**：多分支并行发生 ID 碰撞时：若仅一方尚未冻结，**仅允许**未冻结方换号后重新校验。若极端情况下碰撞双方**均已冻结**，**严禁（MUST NOT）** 原地改写或删除任一已冻结原件，**必须（MUST）** 按以下 3 步消歧：① 保留双方原文件与原哈希；② 在 `records/index/collisions.jsonl` 追加一条冲突隔离与补偿映射记录（含冲突 ID、双方文件路径、各自内容 SHA-256、各自来源提交 SHA、两个新分配的消歧补偿 ID 及操作人/审批引用）；③ 所有后续引用方与派生索引必须引用新补偿 ID 解析至唯一记录，待依赖全部消歧且校验通过后方可解除阻塞。
- **客观判定标准**：
  1. 存在双冻结碰撞时，原双方冻结文件 SHA-256 均未改变。
  2. `records/index/collisions.jsonl` 包含完整的隔离与补偿映射字段（双方来源哈希、两个新唯一 ID 与签发记录），且新补偿 ID 满足 `LOG-09` 正则与全局唯一性。
  3. 后续活跃引用指向冲突旧 ID 而未带补偿映射消歧的数量为 `0`。
- **反例**：发现两条已冻结记录撞号后直接改写其中一条的文件名和正文 ID；仅在群聊或状态快照口头备注“前一条算作旧的”而不写 `collisions.jsonl`。

#### 规则 LOG-11：三类受控注册表治理与对账（所属模块：`CORE`）
- **规则**：项目维护以下三类受控注册表（置于 `records/registry/`），**仅限旧配置授权人类维护**，Agent 绝对只读（对齐 `G-07.4` 与 `G-10.4`），每次变更须附冻结 `ADR`/变更记录：
  1. **`actors.yaml`（`actor_id` 注册表）**：记录 `actor_id`、`actor_type`（`HUMAN|AGENT`）、角色枚举、状态（`ACTIVE|REVOKED`）及归属自然人/实例标识；坚持一主体一有效 ID，严禁新注册 ID 冒充独立复核主体。
  2. **`humans.yaml`（自然人、责任域与最高决策者名单）**：记录唯一自然人 ID、所属责任域（`H-PO|H-TL|H-QA|H-Delivery` 或单人 `OWNER`）、最高决策者标记及有效期。
  3. **`scopes.yaml`（`<SCOPE>` 短码注册表）**：记录 2–8 位大写 ASCII 短码（含固定全局码 `GLB`）、对应模块路径与状态（`ACTIVE|DEPRECATED`）。
  - 每次发版前或里程碑关闭前**必须（MUST）** 执行对账检查：核对提交历史作者、记录内 `actor_id`、签发人及 `<SCOPE>` 是否全部命中对应注册表有效项，存在未登记或已吊销主体越权签发即阻塞。
- **客观判定标准**：
  1. 三类注册表变更提交均由**父提交（旧配置）**授权人类签发，且附对应冻结记录；无 Agent 自改注册表提交。
  2. 对账脚本输出：未登记 `actor_id` 数、已吊销主体违规新签发数、未登记 `<SCOPE>` 数、以及同一自然人借双 `actor_id` 绕过防自审的数量均为 `0`。
- **反例**：Agent 为凑独立复核自行向 `actors.yaml` 添加第二个 ID；直接把未登记短码 `FOOBAR` 写进 `TASK` ID；用已吊销的旧责任人 ID 签发新 `REL`。

---

## 6. 里程碑归档与最小机器可核验清单

#### 规则 LOG-12：里程碑归档、只读索引与审计全量合并扫描（所属模块：`MOD-AUDIT`）
- **规则**：
  1. **归档触发条件**：当里程碑完成或正式发版冻结后，且同时满足“该里程碑内无活跃在途 `TASK`、无未决阻塞 `INC`、无未关闭 `L3` 或待签发 `REL`”时，方可执行归档迁移。
  2. **归档迁移操作**：将已关闭且不属于后续活跃依赖链的历史记录按原相对子目录移入 `records/archive/<milestone>/`，在 `records/archive/<milestone>/ARCHIVE-INDEX.md` 生成只读归档清单（列出归档日期 UTC、里程碑名、全部归档 ID、原路径与文件 SHA-256），并在 `records/index/tombstones.jsonl` 补登对应归档 ID 索引（标记永不重用）。归档区一旦写入即**永久只读**。
  3. **默认跳过与审计全量扫描**：协作 Agent 日常任务默认上下文加载**应当（SHOULD）** 跳过 `records/archive/` 以防止过期历史污染上下文；但所有**合规审计、追溯断链检查、唯一性扫描与碰撞检测脚本**，**必须（MUST）** 合并扫描活跃区、`records/archive/` 全部里程碑子目录及 `records/index/*.jsonl`，**严禁（MUST NOT）** 借归档隐藏历史问题或制造悬空引用。
- **客观判定标准**：
  1. 归档提交不含活跃未关闭任务；`ARCHIVE-INDEX.md` 所列全部成员文件 SHA-256 与归档区实际文件字节一致。
  2. 归档迁移提交后，归档目录内已有文件的 SHA-256 无修改、无删除。
  3. 审计/唯一性/追溯扫描配置与执行日志显式包含 `records/` 活跃区、`records/archive/` 及 `records/index/*.jsonl`；悬空引用数为 `0`。
- **反例**：把尚未解决的 `INC` 塞进 `archive/` 逃避仪表盘告警；审计脚本忽略 `archive/` 导致新分支复用了旧归档 ID 而不报警；归档后原地修改旧归档记录正文。

### 6.1 最小机器可核验清单（汇总自检表）

| 条款号 | 所属模块 | 校验对象 | 客观通过条件（二元判定） | 典型失败反例 |
|---|---|---|---|---|
| `LOG-01` | `MOD-AUDIT` | `records/` 目录树与文件名 | 目录物理互斥；除快照/索引/注册表外一事一文件、文件名含 `id` 且类型匹配子目录 | 多条 ADR 写进同一文件；文件名缺 ID |
| `LOG-02` | `MOD-AUDIT` | `records/snapshot.md` | 唯一可覆盖文件；4 类事件触发更新；无孤立事实或悬空指针 | 替代关系只写快照；交接时不更新指针 |
| `LOG-03` | `CORE`（`03.1`）<br>`MOD-AUDIT`（`03.2`） | 记录头部元数据字段 | UTC 时间戳与 `time_source` 合规；`M` 项与触发 `C` 项零缺失；`L1` 显式 `["N/A-L1"]` | 无时区本地时间；`L1` 留空审批人 |
| `LOG-04` | `MOD-AUDIT` | 模板分档与原因码 | 仅 `L1` 可用内嵌模板 A；`L2/L3` 强制独立 `TASK`+`VER`；原因码全在封闭枚举 | `L2` 内嵌 `VER`；自创原因码 |
| `LOG-05` | `MOD-AUDIT` | 追溯链必填边与反向索引 | 合并全区断链/错配/非法空边为 `0`；反向索引派生、未回改冻结原件；无伪造 `REL` | 回改旧 `REQ` 补反链；无客户造假 `REL` |
| `LOG-06` | `CORE` | `VER` 最小结构与有效断言 | 含树哈希/三版本/环境/命令/日志哈希；`exit_code==0` 且 `assertion_count>=1` 覆盖改动路径 | 跑 `true` 充当 `VER`；无日志摘要 |
| `LOG-07` | `CORE` | 命令清单与合并失效重验 | 命令命中 `verify-commands.yaml` 且维护审批独立；合入树哈希变化后须重验新 `VER` | 同 PR 改测试命令自验；冲突后沿用旧 `VER` |
| `LOG-08` | `MOD-AUDIT` | 冻结哈希与分支保护 | 冻结起点后原文件哈希零变更、零删除；替代同步写入新记录与 `supersession.jsonl`；禁强推 | 原地改已交接 `TASK`；强推抹历史 |
| `LOG-09` | `MOD-AUDIT` | ID 正则、UTC、随机源、竞态锁 | 整串正则通过；UTC 年月一致（含次月 1–7 日宽限）；CSPRNG；主干移动即重扫 | 用本地时区致年月错；顺序号伪随机 |
| `LOG-10` | `MOD-AUDIT` | 撞号隔离与补偿映射 | 双冻结双方原哈希不变；`collisions.jsonl` 含来源哈希与新补偿 ID 且无歧义引用 | 原地改写已冻结撞号文件 |
| `LOG-11` | `CORE` | 三类受控注册表对账 | 仅旧配置授权人类维护（Agent 只读）；提交与记录 100% 对账命中有效项 | Agent 自改 `actors.yaml`；未登记短码 |
| `LOG-12` | `MOD-AUDIT` | 归档索引与全量扫描 | 无在途阻塞项才可归档；`ARCHIVE-INDEX.md` 哈希一致且只读；审计全量扫活跃+归档+索引 | 归档隐藏未决 `INC`；扫描漏归档区 |

### 6.2 规范性表格义务映射（自检闭合）

| 表格位置 | 强制义务摘要 | 绑定条款 |
|---|---|---|
| §1.2 Profile 生效边界矩阵 | `CORE`、`MOD-AUDIT(Lite/Full)` 与 `MOD-CLIENT` 联动边界 | `00-glossary` `G-10.4`、本规范 `LOG-01`–`LOG-12` |
| §3.1 最小必填字段矩阵 | 7 类记录必填/条件/可空字段、`N/A-L1`、`OWNER`、`spec_version` 与 UTC 来源 | `LOG-03.1`、`LOG-03.2` |
| §3.3 追溯链必填边矩阵 | 内部小修、研发、故障、取消与对外 `REL` 合法闭环与原因码 | `LOG-05` |
| §6.1 最小机器可核验清单 | 全部条款单模块归属、二元判定条件与典型反例索引 | `LOG-01`–`LOG-12` |
