# 架构决策记录（ADR）

> 采用 [MADR 4](https://adr.github.io/madr/)；文件名 `NNNN-short-title.md`，四位编号从 `0001` 起，`0000` 固定给「采用 MADR」。
> 状态：agent 只起草 `proposed`；人确认后改 `accepted`。接受后不改正文，改变决定时新增 ADR 并回链 `superseded_by`。
> 本仓停更，2026-12-20 只做最小补齐：建索引、模板与 0000；不追溯、不改写历史文档。

## 索引

| ADR | 标题 | 状态 | 日期 |
|---|---|---|---|
| [0000](0000-adopt-madr.md) | Adopt MADR 4 for architecture decisions | accepted | 2026-12-20 |

暂无其他 ADR。

## 现状盘点（2026-12-20）

- 2026-12-20 之前本仓没有 `docs/adr/`，也没有可迁移的历史 ADR；本次不把旧文档追认成 ADR。
- `docs/` 下 22 份 Markdown 是设计、需求、阶段汇报与实验/回归结果，属于历史资料，不是决策记录：
  - 设计/需求：`QA-skill开发文档-0813.md`、`QA-skill开发方向.md`、`qa-skill-mvp-requirements.md`、`phase 2阶段需求文档.md`
  - 阶段汇报：`phase 1阶段开发汇报.md`、`phase 2阶段开发汇报.md`、`phase1阶段汇报.md`
  - 实验/回归：`p1`–`p12`、`real-issue-benchmark-20260813-results.md`、`real-issue-smoke-benchmark-plan.md`、`phase2-real-project-validation-plan.md`、`p9-cross-run-memory-design-20260814.md`
  - 调研索引：`research-sources.md`（正文目录在 `.gitignore` 中，不随仓库分发）
- 本仓没有 `tools/adr.mjs`，也没有 CI；索引手工维护，新增 ADR 时同步本表。

## 最小补齐清单（本目录）

| 项 | 状态 |
|---|---|
| `README.md` 索引与本页盘点 | 本次新增 |
| `template.md`（MADR 4） | 本次新增 |
| `0000-adopt-madr.md`（采用记录） | 本次新增 |
| 历史决策迁移 | 不做：没有历史 ADR，旧文档保持原位 |
| ADR 自动编号/索引脚本 | 不做：停更仓不引入新工具 |

## 什么时候写 ADR

- 影响架构、对外契约、数据/权限边界、长期约定或不可逆取舍的决定。执行细节不写。
- 一个决定一个文件；`proposed` 起稿，人确认后 `accepted`；接受后原文不动，改变决定用新 ADR supersede 并回链。
- 架构类工单在 PR 里带 `docs/adr/` 改动，或写明 `ADR-exempt: <原因>`。

## 验证方式（无 CI）

本目录是纯 Markdown，验证分两层：

1. **结构一致性**（人工/脚本均可）：本页索引里的每个链接都存在；每个 `NNNN-*.md` 都在索引里；frontmatter 的 `status` 与索引一致。
2. **不破坏现行契约**：`node --test tests/qa-report-scope-boundary.test.mjs`，2026-12-20 基线 2 pass / 0 fail。

建议后续（不在本次范围）：加一个 docs 链接检查脚本并接 CI；本仓停更期间先靠 PR 人工核对。

## 相关入口

- 项目记忆：[`../../AGENTS.md`](../../AGENTS.md)
- OpenWiki 首页：[`../../openwiki/index.md`](../../openwiki/index.md)
- 当前 skill：[`../../qa-skill/SKILL.md`](../../qa-skill/SKILL.md)
