# 生成教程

为一个主题建立完整课程地图，并只写第一部分。

**先读：** `<SKILL_DIR>/references/writing-core.md`、`knowledge-ledger.md`、`metadata.md`。本文件只规定生成流程；结构、配额、canonical ledger 与 schema 以三份共享规范为准。

## 不可变边界

- 一次只写 `<COURSE_DIR>/part-01.md`，不写多个 Part，不写 `index.md`。
- 新课程目录中，正文只放根目录；所有辅助文件放 `<COURSE_DIR>/_lathe/`。
- 第一部分按 writing-core.md 的**构建/地基/承接配额**与总章上限；候选不足 4 时不凑数。
- 生成时建立**覆盖完整学习目标的知识点池**；`course_plan` 只写 2–12 项 Part 级叙事大纲，**不把任何点分配给 Part**，点级状态只写 canonical 知识表。
- 用户确认写前计划前不写正文。

## 协议

1. **解析配置并确认保存位置。** 按 SKILL.md 解析 `~/.lathe/config.json`。每次生成都展示默认基础目录并确认；不得静默采用。
2. **一轮分组提问。** 一次收集保存位置、slug、知识画像三问、主题新颖度、voice、至多一个澄清问题、仓库、工具版本、学习目标，以及“知识清单策略”三选一。保存位置与知识画像必须问；其余给建议值并标 `[默认]`，用户可说“默认”。
3. **检查冲突。** 在研究前检查 `<保存位置>/<slug>/` 和 `tutorial_paths[slug]`；已有课程绝不覆盖，让用户选择改 slug、改为续写或取消。
4. **确定语言与主锚点。** 语言按 SKILL.md；主锚点从速查表选一个 id。默认 `plainspoken` 不读 voice.md。
5. **先研究。** 按 writing-core.md 的 `topic_novelty` 预算研究主题，锁定版本并建立关键事实覆盖。
6. **建立完整知识点池与叙事大纲。** 根据主题、目标、研究结果和清单策略，先形成覆盖完整学习目标的知识点集合，按学习依赖和推荐顺序逐行写入 canonical 表（**行序就是默认选点顺序**）。再写 2–12 项 `course_plan` 作为叙事大纲；每个大纲项只含 part、标题、目标、前置，**不写任何知识点 ID，也不把点分配到 Part**。
7. **选择 part-01。** 按 knowledge-ledger.md 的优先级与 writing-core.md 的配额，从**全池**选出 part-01；候选不足 4 时不凑数，地基/承接按各自额度。选点依据要写进计划：用户目标、知识画像、本次可交付的代码里程碑、池中行序、到期承诺。若导入条目备注含 `深度=做/讲/知`，保留该深度并按 writing-core.md 的三档标准写作；`知` 优先 `mergeable` 或 `foundation`，不要自动升格为完整构建章。其余点保持 `planned`，本次新增/承诺装不下的可改 `queued`；不要塞进 `next_hook`。
8. **写前确认。** 展示完整 `course_plan` 叙事大纲、清单归一化/去重结果、part-01 选点与**选点依据**、未选候选及原因、章数与闸门结果，等待用户确认。生成时不可用“直接写”或 `--no-confirm` 跳过。
9. **写入新布局。** 创建 `_lathe/`，写根目录 `part-01.md`、`_lathe/metadata.json`、`_lathe/knowledge-points.md`（七列）与 `_lathe/solutions.md`（Part 1 答案分段）；正文按 writing-core.md 结构，在 H1 后插入未验证横幅，写清结束状态、下一部分起始状态、非目标、练习承接和未选候选。不得回写或预写其他 Part。
10. **自检与试跑。** 文件落盘后执行 writing-core.md 的两轮自检，并运行 `part_lint.py`、`trial_run.py --run`、`ledger_check.py <COURSE_DIR> --receipt part-01.md --structure` 和 `--continuity`。命令都传课程根目录；失败先修再交付。
11. **登记位置。** 保存到非默认基础目录时登记 `tutorial_paths[slug]`；默认基础目录无需重复登记。
12. **询问是否验证。** 文件落盘、两轮自检与交付前试跑都通过后，用一条消息询问，**不要自动执行**：「教程已生成并通过交付前试跑。要现在跑一次端到端验证吗？`[Y/n]`」
    - 回 `Y` 或直接回车 → 读取 `verify.md`，按其协议验证当前课程。新课程工作区不存在属正常：`verify.md` 步骤 4 会创建并全量执行，不要因此重新询问保存位置。
    - 回 `n` → 跳过；交付里写明「状态：未验证」并给出 `/lathe 验证 <slug>`。
    - 本次消息含 `不验证` / `--no-verify` → 不问，直接跳过。
    - **未获答复前不写 verify-result、不改 `metadata.status`、不动验证状态横幅。**
13. **可选同步面试文档。** 仅本次含独立 `面试` / `interview` token 时，按 interview.md 创建 Part 1 分段；fallback 路径按 SKILL.md 的布局规则。**本步排在步骤 12 之后**：验证的版本冲突修复会改正文，面试分段不应基于旧正文。

## 一轮分组提问

用一条消息列出以下项目。用户回复“可以”即采用所有默认值；知识画像未答时按 `beginner` + 空领域 + `new-areas` 处理，只追问被明确否定的项。

**选项格式（本文件所有单选/多选统一）：** 中文课程写“中文标签（English 枚举）”，例如 `没听过（none）`；非中文课程按 `language` 本地化，English 枚举仍放在括号里，例如 `Never heard (none)`。metadata 只存 English 枚举，不存中文标签。

1. **保存位置：** 展示 config 默认目录，必须取得答复。
2. **slug：** 提议 kebab-case 永久标识并确认。
3. **知识画像三问（第一次生成新课程必问；续写不重复问）：**
   - **a. 编程经验（5 选 1）：** 没写过/只会照抄（`novice`）、会基础语法，能写小脚本（`beginner`）、能独立写小项目（`intermediate`）、能维护生产项目（`advanced`）、能设计系统/教别人（`expert`）。默认 `beginner`，不默认假设用户有经验。
   - **b. 项目领域掌握度：** 根据主题先提议 3–8 个领域（用户可增删改名），逐项让用户选：没听过（`none`）、听过但说不清（`heard`）、能看懂示例但不能独立写（`follow`）、能独立用（`use`）、能教别人/能设计（`teach`）。领域名不是固定枚举，随项目变化；用户说“默认”时留空，后续按 `experience_level` 保守解释。
   - **c. 术语解释策略：** 所有技术术语首次出现都解释（`all`）/ 只解释不熟领域的术语（`new-areas`，默认）/ 不主动解释，用户问再讲（`on-request`）。
   - 三问合并进同一轮消息，不要拆成多轮；答案写入 `experience_level` 与 `learner_profile`。用户明确说“默认”时：`experience_level=beginner`、`domains={}`、`term_explanation=new-areas`。
   - **旧课程续写**不强制补问；缺 `learner_profile` 时按 `experience_level` 推断（`topic_novelty` 只影响地基/研究）。
4. **主题新颖度：** 全新领域（`new`）/ 有相邻经验（`adjacent`）/ 已经熟悉（`familiar`）；默认按经验映射，无法判断取更高新颖度。它只影响研究与地基，不替代知识画像。
5. **voice：** 平实精确（`plainspoken`，默认）/ 陪伴式（`companion`）/ 工匠式（`craftsman`）或自定义。
6. **澄清问题：** 主题确实含糊时最多一个；否则“无需补充” `[默认]`。
7. **仓库：** URL 与分支；独立课程为“无” `[默认]`。
8. **工具链版本：** 提议明确稳定版本并确认。
9. **学习目标：** 提议一句可评估目标并确认。
10. **知识清单策略：** 必须三选一：
   - **自动生成完整清单（`auto`，默认）**：基于目标和研究生成整门课的完整知识点集合；
   - **使用用户清单（`user`，粘贴或路径）**：读取本条消息中的清单或用户指定文件；外部文件只读；
   - **合并（`merge`）**：自动生成完整清单，再与用户粘贴/路径清单逐条归一化、拆分和去重。
11. **面试文档位置：** 仅带面试 token 且文档不存在时加入，展示 SKILL.md 三档解析结果。

用户清单或合并模式下，逐字保留用户原意到“备注”，所有条目归一化进**同一个** canonical 知识表。外部路径不是第二事实源；导入后后续只读知识表。若同时给了粘贴内容和路径，先让用户选一个用户来源，不能静默重复导入。

## slug 冲突

研究前检查 `<保存位置>/<slug>/`：

- 不存在：继续。
- 已存在：读取其 metadata 位置或 part 标题识别课程，停止写入并给出：换 slug、改为续写、取消。
- 同一 slug 已登记在其他目录：同时报告并提示 `/lathe 扫描` 可校正。

绝不覆盖已有 part 或任一位置的 metadata。

## 完整知识点池与写前确认

先把学习目标分解为完整知识点池，再写 Part 级叙事大纲；**不要预先决定“每个 Part 讲哪几个点”**。确认消息至少包含：

```text
课程大纲（2–12 Part，仅叙事方向）
1. <标题> — <目标>
...

写前计划确认（part-01）
① 清单：自动 / 用户 / 合并；归一化与去重 …
② 选点依据：用户目标 … ｜ 知识画像 … ｜ 可交付代码里程碑 … ｜ 池中行序 … ｜ 到期承诺 …
③ 本部分讲：<ID 列表>（构建 N / 配额；少于 4 说明候选耗尽；地基 F；承接 C；总章 T / 上限）
④ 未选候选与原因：<池中行序前几条；为什么这次不讲>
⑤ 闸门/大纲调整：<仅触发时>
⑥ 读者画像与术语策略：编程经验 <...>；领域掌握度 <...>；术语策略 <all/new-areas/on-request>；本部分需解释的术语 → 首次出现章节 → 定义方式
```

确认后才创建目录和正文。用户调整大纲时只改 `course_plan`，**不要**去改知识表的 Part 字段（当前 schema 已没有这个字段）；点的优先级由行序和承诺表达。

## 写入文件

在用户确认的保存位置创建：

```text
<COURSE_DIR>/
├── part-01.md
└── _lathe/
    ├── metadata.json
    ├── knowledge-points.md
    └── solutions.md
```

没有研究归档、验证结果或面试文档时不要预建空文件。

### `_lathe/metadata.json`

按 `<SKILL_DIR>/assets/metadata.template.json` 的完整字段写入；字段语义见 `metadata.md`，不在本文件复制 schema。生成时读模板，续写只读现有 metadata。生成时至少确保：当前技能版本、`parts: ["part-01.md"]`、`part_versions`、2–12 项 `course_plan`、`status: "unverified"`、写作约束、来源、空或真实的接口变更、知识画像 `learner_profile`（含 `domains` / `assumed_knowledge` / `term_explanation`），以及可从正文/知识表重建的 continuity。`verify_workspace` 使用规范规定的新布局路径；不要添加任何点级状态、ID 或练习承接镜像。

### `_lathe/knowledge-points.md`

使用 knowledge-ledger.md 的固定标题、进度行、六态统计和唯一连续七列表。**表头、列顺序与示例只在 knowledge-ledger.md §2 维护，本文件不重复**；生成时按该节渲染，数据行写完后重建进度与六态缓存。

part-01 已讲点写 `taught` + `at:`；本次装不下的点写 `queued` 或保持 `planned`；重复点保留为 `duplicate`。外部导入条目在备注按 knowledge-ledger.md 写结构化 `用户原文=…；深度=…；标记=…；原编号=…；个人掌握=…`，不得把完成度写成 `taught`。

### `_lathe/solutions.md`

按 `references/solutions.md` 写 Part 1 答案分段：每道必做四件套（思路 / 参考实现 / 常见错法 / 自检），选做只给思路与入口。结构与示例只在 solutions.md 维护，本文件不重复。正文 `## 练习` 末尾只放指针行，**答案不进正文**。

## 开头、结尾与练习

- 开头直接进入具体场景、可核实主张、克制引文或读者困惑；禁止“在本教程中我们将”“欢迎来到”“让我们开始”。
- `## 接下来` 写衔接与结尾反思；`next_hook` 只缓存语境，不存知识点状态。
- 必做 3–5、选做 0–3，总数 ≤8；必做最多 2 道引入新概念，并按 knowledge-ledger.md 写成 `carry` 承诺。选做新概念只给线索与官方入口，默认不入表。
- `## 来源` 只列本部分实际引用来源。

## 交付

结果开头直接给 canonical 路径和进度，例如：

```text
知识表：<COURSE_DIR>/_lathe/knowledge-points.md
进度：已完成 X / 计划内 Y（Z%）；queued Q；下一项 Part 2「…」
```

随后粘贴覆盖回执、章数、试跑与账本检查结果，并报告：

- 教程路径与 `part-01.md`；
- 答案文档路径（`_lathe/solutions.md`）与本次新增的 Part 分段；
- 本次顺延/去重/用户处置；
- 验证结果（按步骤 12 的实际执行写）：`验证：已通过（mode=full，N/N 检查点）` / `验证：未通过（part-01 第 k 步：<错误摘要>）` / `验证：跳过（缺 <工具>）` / `状态：未验证（按你的选择跳过），可运行 /lathe 验证 <slug>`；
- `/lathe 续写 <slug>`、`/lathe 提问 <slug> part-01.md`；
- 带面试 token 时的实际面试文档路径。
