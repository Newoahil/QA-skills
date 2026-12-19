---
type: guide
title: 仓库总览与现状
description: QA-skills 的仓库边界、目录职责、停更状态、文档与测试基线，以及 2026-12-20 的最小治理补齐范围。
tags: [overview, repository-status, governance, qa-skill]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T19:33:01.286Z
sources:
  - id: openwiki-source-1007f4aa39e23b026662e19c
    resource: repo://_archive/README.md
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-04db8472338b1a7c59509121
    resource: repo://benchmarks/real-projects/manifest.json
  - id: openwiki-source-6531c83ab1af3ff8c8356fa2
    resource: repo://benchmarks/swe-bench-verified/candidates.json
  - id: openwiki-source-93aaf25b257018e8134524aa
    resource: repo://docs/adr/0000-adopt-madr.md
  - id: openwiki-source-ad966d6b0a022a609a8c370f
    resource: repo://docs/adr/README.md
  - id: openwiki-source-ed1cc5310e1779e695db6f1b
    resource: repo://docs/QA-skill%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3-0813.md
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-8d69775ed79bf1c8ebcfd5f5
    resource: repo://tests/functional-validation/contracts.test.mjs
  - id: openwiki-source-0c46275e99eeb041037593df
    resource: repo://tests/functional-validation/README.md
  - id: openwiki-source-c39e49e68b8f1c15c9747a3a
    resource: repo://tests/qa-report-scope-boundary.test.mjs
  - id: openwiki-source-c89fab29524785c773832194
    resource: repo://tests/qa-skill-pack.test.mjs
generated: { by: "claude-code", at: "2026-12-19T19:33:01.286Z" }
---

# 仓库总览与现状

## 定位

QA-skills 是一个给 [opencode](https://opencode.ai/) 使用的、证据优先的 QA skill 仓库。它把「一次可信的 QA 判定必须建立什么、必须守住什么边界」写成 agent 的方向约束，而不是逐步 SOP；当前唯一维护的产物是 `qa-skill/`。

仓库在 2026-08 完成从「六组件流水线 SOP」到「QA Prior」的重构后停更。停更意味着：没有新工单不修改 `qa-skill/`、`tests/` 或 `benchmarks/`；2026-12-20 的治理任务只补文档与索引。

## 目录职责

| 路径 | 职责 | 状态 |
|---|---|---|
| `qa-skill/` | 当前 QA skill：`SKILL.md`、`agents/`、`references/` | 维护中，但停更期间不改 |
| `tests/` | Node 内置测试；包含现行契约与历史流水线契约 | 混合，见「验证基线」 |
| `docs/` | 设计、需求、阶段汇报、p1–p12 实验与回归结果 | 历史资料，不是现行流程 |
| `docs/adr/` | MADR 4 索引、模板与 0000 采用记录 | 2026-12-20 最小补齐 |
| `openwiki/` | 本 wiki 的首页与仓库记忆 | 2026-12-20 最小初始化 |
| `_archive/` | 已弃用的 `qa-skill-minimal` 实验产物 | 只读历史，禁止安装 |
| `benchmarks/` | 真实项目与 SWE-bench 候选清单 | 冻结/草稿，不构成有效性证据 |
| `AGENTS.md` | 项目记忆、边界与验证基线 | 2026-12-20 新增 |

## 现行产物与历史产物

- **现行**：`qa-skill/SKILL.md` 是 QA Prior 主文档；`qa-skill/agents/qa.md` 与 `qa-facet.md` 用 opencode permission 把只读边界焊死；`qa-skill/references/` 里的 `using-qa.md`、`full-qa.md`、`qa-memory.md` 按场景条件加载。细节见 [qa-skill 契约与边界](qa-skill/contract.md)。
- **已退役**：早期 `using-qa / qa-triage / qa-plan / qa-execute / qa-conclude / qa-lite` 多文件流水线已整体退役，相关结构只保留在历史文档和部分旧测试断言里。
- **禁止安装**：`_archive/qa-skill-minimal/` 是重构期间的实验分支；它会让 skill 列表出现错误的 `qa-skill-minimal`，安装时只复制 `qa-skill/`。
- **历史资料**：`docs/` 下的阶段汇报与 p1–p12 结果记录的是当时实验，不能据此推断当前行为；`benchmarks/` 的清单仍是 draft，不能当作 skill 有效性的证明。

## 文档与决策入口

- 安装与用法：仓库根 `README.md`；详细开发背景：`qa-skill/README.md`。
- 项目记忆与维护边界：`AGENTS.md`。
- 决策记录：`docs/adr/README.md`。本仓此前没有 ADR；2026-12-20 只建立 MADR 4 索引、模板和 0000 采用记录，没有追溯或改写历史文档。
- 仓库 wiki：本页与 [快速开始](quickstart.md)。

## 验证基线（无 CI）

本仓没有 `.github/workflows`（OpenWiki 初始化生成的定时更新工作流未保留），也没有 `package.json`；测试直接用 Node 内置 runner 运行。2026-12-20 在 Node v24.16.0 上实测：

| 命令 | 结果 | 用途 |
|---|---|---|
| `node --test tests/qa-report-scope-boundary.test.mjs` | 2 pass / 0 fail | 现行报告边界的最小回归 |
| `node --test tests/functional-validation/contracts.test.mjs` | 42 pass / 2 fail | 既有失败 `FV-SKILL-006`、`FV-ARTIFACTS-007`，与文档改动无关 |
| `node --test tests/qa-skill-pack.test.mjs` | 大量失败 | 历史契约仍按已退役流水线断言，不是现行门禁 |

因此，文档/索引类改动的最低验证是保持 `tests/qa-report-scope-boundary.test.mjs` 全绿，并人工核对新增链接与索引；本仓停更期间不新增 CI。

## 最小治理补齐（2026-12-20）

本次只动文档与索引：

1. 新增 `AGENTS.md`，作为项目记忆与维护边界入口。
2. 新增 `docs/adr/README.md`、`template.md`、`0000-adopt-madr.md`，建立 MADR 4 索引；不迁移历史文档。
3. 初始化最小 `openwiki/`（快速开始、本总览、qa-skill 契约），由 OpenWiki 生成首页与索引；初始化产生的定时更新工作流未保留，仓库保持无 CI。
4. 在根 `README.md` 增加「治理与索引」入口。

不改 `qa-skill/`、`tests/`、`benchmarks/` 或任何业务内容。

## 相关页面

- [快速开始](quickstart.md)
- [qa-skill 契约与边界](qa-skill/contract.md)
