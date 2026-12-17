# AI 开发协作规范工作台（ai-collab-spec-workshop）

本仓库是 **Gemini、Dot、Muse** 三工具与人类 Owner 协同起草、审校《AI 开发协作规范》的本地与远程协作工作台。

## 一、目录结构

```text
ai-collab-spec-workshop/
├── README.md                  # 工作台协作规则与流程说明
├── workbench/                 # 过程区（发布时丢弃）
│   ├── decisions.md           # 已确认全局/模块级硬约束与已否决方案
│   ├── open-questions.md      # 待访谈收敛的开放问题清单
│   ├── prompts/               # 三工具角色指令
│   │   ├── gemini-drafter.md
│   │   ├── dot-logic-review.md
│   │   └── muse-redteam.md
│   └── reviews/               # 独立审稿单目录（<模块>-dot.md / <模块>-muse.md）
└── spec/                      # 纯净成品区（最终对外/对内发布的规范正文）
    ├── 00-glossary.md
    ├── 01-project-docs.md
    ├── 02-content-logging.md
    └── 03-multi-agent-collab.md
```

## 二、隔离铁律

1. **`workbench/` 仅用于协作过程，发布时丢弃**：包含决策台账、待决问题、工具提示词与审稿记录，不进入最终规范交付物。
2. **`spec/` 为纯净成品区**：严禁出现 `Gemini`、`Dot`、`Muse`、`GitHub` 或任何具体 AI 产品、模型、协作平台的名称与隐含依赖；仅定义抽象角色、纯文本协议与通用工程门禁。

## 三、分支规范

- 每个模块独立开设草稿分支：`draft/<编号-模块名>`（例如 `draft/00-glossary`、`draft/01-project-docs`）。
- 严禁任何工具直接向 `main` 分支推送提交。
- 仅由 **人类 Owner** 审核并合并 PR 至 `main`。

## 四、权限矩阵

| 角色 | 职责定位 | 允许写入范围 | 明确禁止 |
|---|---|---|---|
| **Gemini** | 访谈 / 起草 / 修订 / 总审 | `spec/*`、`workbench/decisions.md`、`workbench/open-questions.md` | 禁止合并 `main`；禁止修改 `workbench/reviews/*` |
| **Dot** | 逻辑与边界审稿 | 仅可写 `workbench/reviews/<模块>-dot.md` | 严禁修改 `spec/*` 与 `workbench/decisions.md` |
| **Muse** | 零背景盲审 / 钻空子红队 | 仅可写 `workbench/reviews/<模块>-muse.md` | 严禁修改 `spec/*` 与 `workbench/decisions.md` |
| **人类 Owner** | 裁决与发布 | 全权裁决审稿单、管理分支并合并 `main` | — |

## 五、单模块 5 步闭环

1. **定边界**：人类 Owner 与 Gemini 通过访谈收敛本模块关键问题，将拍板结论写入 `workbench/decisions.md`，并更新 `workbench/open-questions.md`。
2. **起草与开 PR**：Gemini 切出 `draft/<编号-模块名>` 分支，严格按已确认约束起草 `spec/<编号-模块名>.md`（每条核心规则必须具备“规则 + 客观判定标准 + 反例”），提交并开启 PR。
3. **并行盲审**：Dot 与 Muse 分别切至同一 `draft/<编号-模块名>` 分支并行独立审稿，各自输出到 `workbench/reviews/<模块>-dot.md` 与 `workbench/reviews/<模块>-muse.md`（提交前务必执行 `git pull --rebase` 以避免推送冲突）。
4. **人类裁决**：人类 Owner 审阅两份审稿单，在每条意见的 `人类裁决` 栏明确标注 `[采纳]`、`[拒绝: 理由]` 或 `[暂缓]`。
5. **修订与合入**：Gemini 仅按 `[采纳]` 项修订 `spec/`，将 `[拒绝]` 摘要记入 `workbench/decisions.md` 的已否决表，将 `[暂缓]` 转回 `workbench/open-questions.md` 并同步新增决策；确认无误后由人类 Owner 合并 PR 至 `main`。
