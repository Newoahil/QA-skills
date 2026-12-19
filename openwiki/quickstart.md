---
type: quickstart
title: QA-skills 快速开始
description: 第一次进入 QA-skills 的任务路由：仓库现状、安装到 opencode 的确定性步骤、调用方式、验证基线，以及治理文档入口。
tags: [quickstart, install, opencode, verification, governance]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T19:33:01.286Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-ad966d6b0a022a609a8c370f
    resource: repo://docs/adr/README.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-c39e49e68b8f1c15c9747a3a
    resource: repo://tests/qa-report-scope-boundary.test.mjs
  - id: openwiki-source-c89fab29524785c773832194
    resource: repo://tests/qa-skill-pack.test.mjs
generated: { by: "claude-code", at: "2026-12-19T19:25:11.333Z" }
---

# QA-skills 快速开始

## 先知道三件事

1. 本仓已停更：没有新工单不改 `qa-skill/`、`tests/`、`benchmarks/`；治理只维护文档与索引。
2. 唯一需要安装的是 `qa-skill/`；`_archive/qa-skill-minimal/` 已弃用，装了会造成 skill 名冲突。
3. 本仓没有 CI；验证用 `node --test`，基线见下文。

## 安装（给 agent 的确定性步骤）

源与目标：

```text
qa-skill/SKILL.md          -> ~/.config/opencode/skills/qa-skill/SKILL.md
qa-skill/references/*      -> ~/.config/opencode/skills/qa-skill/references/
qa-skill/agents/qa.md      -> ~/.config/opencode/agents/qa.md
qa-skill/agents/qa-facet.md -> ~/.config/opencode/agents/qa-facet.md
```

规则：

- skill 目录只放 `SKILL.md` + `references/`；**不要**把 `agents/` 复制进 skill 目录，两个 agent 必须单独装到 agents 目录。
- 只安装 `qa-skill/`，不要安装 `_archive/`。
- 安装后重启 opencode。
- 自检：`qa` 与 `qa-facet` 出现在 agent 列表；加载 skill 时 `metadata.dir` 指向 `.../skills/qa-skill` 且不含 `old-backup`；QA 报告含且仅含一行 `Overall Status:`。

Windows PowerShell 与 macOS/Linux 的复制命令见仓库根 `README.md` 的「For agents」一节。

## 调用

- **推荐**：开发/主 agent 用 `task(subagent_type:"qa")` 派独立只读 QA，并在 prompt 里给目标变更、预期行为与 repo 路径。
- **人工**：Tab 切到 `qa`，或 `@qa`。
- **降级**：开发 agent 自己加载 skill 做自检；只读只靠自觉，不能替代独立 QA。
- **全项目**：请求里说明「对整个项目 / 质量门禁 / 发版检查」，agent 会条件加载 `references/full-qa.md`；范围不明确时会先确认是单个改动还是整个项目。
- **修复闭环**：拿到报告后由调用方在用户授权下修复/搭环境，再派 QA 复验，通常 1–2 轮上限。QA 自身不修、不装依赖、不 ship。

## 验证（无 CI）

在仓库根运行：

```bash
node --test tests/qa-report-scope-boundary.test.mjs
```

2026-12-20 基线（Node v24.16.0）：2 pass / 0 fail。这是停更期间应保持全绿的最小回归。

另外两组测试是历史状态，不要当作现行门禁：

- `node --test tests/functional-validation/contracts.test.mjs`：42 pass / 2 fail（`FV-SKILL-006`、`FV-ARTIFACTS-007` 为既有失败）。
- `node --test tests/qa-skill-pack.test.mjs`：大量失败，因为断言仍指向已退役的多文件流水线。

## 接下来读什么

| 想知道 | 读 |
|---|---|
| 仓库边界、目录职责、测试基线 | [仓库总览与现状](overview.md) |
| QA 的判定、只读权限、facet 与条件加载 | [qa-skill 契约与边界](qa-skill/contract.md) |
| 安装与用法全文 | `README.md`、`qa-skill/README.md` |
| 项目记忆与维护边界 | `AGENTS.md` |
| 决策与历史文档盘点 | `docs/adr/README.md` |
| 历史实验与回归结果 | `docs/p*.md`、`tests/regression/README.md` |

## 边界

- 停更期间要改 `qa-skill/` 或测试，先开新工单，不要借治理任务顺手改业务内容。
- `docs/` 里的阶段汇报和实验结果是历史资料，不代表当前流程。
- 本仓是个人仓（`Newoahil/QA-skills`），项目记忆随仓库提交；不要把记忆另存到云端正本。
