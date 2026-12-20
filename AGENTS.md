# QA-skills · 项目记忆

> 这份跟着仓库走；谁 clone 谁就有。最后核实：2026-12-20。
> 仓库状态：停更（2026-08 完成 QA Prior 重构后不再新增功能）。治理只维护文档与索引，不改 `qa-skill/` 的内容。

## 是什么

给 opencode 用的证据优先 QA skill：对一个 bounded 变更（默认）或整个项目（条件加载）做只读质量验证，产出带唯一 `Overall Status:` 的报告与测试用例设计。

当前唯一维护产物是 [`qa-skill/`](qa-skill/)（prior 风格，六阶段思考框架，不是流水线）。`_archive/qa-skill-minimal/` 是已弃用实验分支，**不要安装**。

## 目录

| 路径 | 职责 |
|---|---|
| `qa-skill/SKILL.md` | 当前 QA prior 主文档 |
| `qa-skill/agents/` | `qa` 只读 orchestrator、`qa-facet` 只读 facet 子 agent |
| `qa-skill/references/` | `using-qa`、`full-qa`、`qa-memory` 三个条件加载参考 |
| `tests/` | Node 内置测试；部分是历史契约，见「验证」 |
| `docs/` | 设计文档、阶段汇报与实验/回归结果（历史资料） |
| `docs/adr/` | ADR 索引、MADR 4 模板与 0000 采用记录（2026-12-20 建立） |
| `openwiki/` | OpenWiki 首页与最小仓库记忆（2026-12-20 初始化） |
| `_archive/` | 已弃用产物，只读历史，不安装 |
| `benchmarks/` | 冻结的基准清单/候选，不是现行流程 |

## 先读

1. 本文件
2. [`README.md`](README.md)（安装与用法）
3. [`qa-skill/README.md`](qa-skill/README.md)（详细使用文档）
4. [`docs/adr/README.md`](docs/adr/README.md)（决策与历史文档盘点）
5. [`openwiki/index.md`](openwiki/index.md)（仓库 wiki 首页）

## 边界

- **停更**：没有新工单不修改 `qa-skill/`、`tests/`、`benchmarks/`；治理任务只动文档与索引。
- **只读 QA**：`qa` / `qa-facet` 的只读由 opencode permission 焊死；不要通过安装步骤或配置绕过。
- **安装**：只安装 `qa-skill/`；不要安装 `_archive/`。
- **记忆归属**：本仓是个人仓（`Newoahil/QA-skills`），项目记忆随仓库提交（Mylords ADR-0021）；不把记忆搬到云端正本。
- **历史资料**：`docs/` 中的 p1–p12 结果与阶段汇报记录的是当时实验，不代表当前流程；不要据此改 skill。

## 验证

本仓无 CI、无 `package.json`；用 Node 内置测试直接验证。

2026-12-20 基线（Node v24.16.0）：

| 命令 | 结果 | 说明 |
|---|---|---|
| `node --test tests/qa-report-scope-boundary.test.mjs` | 2 pass / 0 fail | 现行报告边界的最小回归；文档改动后应保持 |
| `node --test tests/functional-validation/contracts.test.mjs` | 42 pass / 2 fail | 既有失败：`FV-SKILL-006`、`FV-ARTIFACTS-007`，与文档无关 |
| `node --test tests/qa-skill-pack.test.mjs` | 大量失败 | 历史契约仍按已退役的多文件流水线断言；**不是现行门禁** |

建议的未来验证（不在本次范围）：给 `docs/` 加一个链接/路径存在性检查，并把它接进 CI；本次不新增 CI。

> OpenWiki 初始化会生成 `.github/workflows/openwiki-update.yml` 定时更新工作流；本仓停更且约定无 CI，本次未保留它。恢复开发后再决定是否接入。

## 改文档时

- ADR 按 [`docs/adr/template.md`](docs/adr/template.md)，文件名 `NNNN-short-title.md`；agent 只起草 `proposed`，人确认后改 `accepted`。
- 已接受的 ADR 不改正文，改变决定时新增 ADR 并回链。
- 索引与正文保持一致；新增/改名 ADR 时同步 [`docs/adr/README.md`](docs/adr/README.md)。

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

Use the repository's documented maintenance process to refresh generated pages after source changes. Check its configuration and completed runs before relying on automatic updates. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->
