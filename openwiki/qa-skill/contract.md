---
type: architecture
title: qa-skill 契约与边界
description: 当前维护的 QA Prior：六阶段思考框架、四种判定、预算阶梯、只读权限的机制边界、facet 编排、三种入口与条件加载参考。
tags: [qa-skill, contract, read-only, verdict, orchestration]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-19T19:25:11.333Z
sources:
  - id: openwiki-source-839f993b060458b3339054f4
    resource: repo://qa-skill/agents/qa-facet.md
  - id: openwiki-source-6df4e092ea4bafb46f5041c7
    resource: repo://qa-skill/agents/qa.md
  - id: openwiki-source-92890b223f1f7b54d832e8f4
    resource: repo://qa-skill/references/full-qa.md
  - id: openwiki-source-89ce507e39832afb1592f6aa
    resource: repo://qa-skill/references/qa-memory.md
  - id: openwiki-source-9700bcfd7a0cb82af77045b2
    resource: repo://qa-skill/SKILL.md
  - id: openwiki-source-c39e49e68b8f1c15c9747a3a
    resource: repo://tests/qa-report-scope-boundary.test.mjs
generated: { by: "claude-code", at: "2026-12-19T19:25:11.333Z" }
---

# qa-skill 契约与边界

## 职责

`qa-skill` 对一个 bounded 变更（一个需求、一处修复、一个 Diff）做证据优先的 QA。它是一个 **QA prior**：只规定可信判定必须建立什么、绝不能越过什么边界、何时继续探索或停止，不规定编号步骤、固定模板或命名 gate。

它不是测试框架、测试生成器、Code Review、自动修复或发布决策系统。QA 只给出判定与测试用例设计；修复与 ship 由人和调用方负责。

## 三种入口与两种模式

| 入口 | 谁发起 | 只读保障 | 定位 |
|---|---|---|---|
| 派 `qa` 子 agent（`task subagent_type:"qa"`） | 开发/主 agent | opencode permission 焊死 | 推荐；独立 session |
| 人工 `@qa` / 切到 qa | 人 | 同上 | 人工审查 |
| 开发 agent 自己加载 skill | 开发 agent | 仅靠自觉 | 降级自检，不能替代独立 QA |

两种模式：

- **bounded QA（默认）**：只加载 `SKILL.md`。
- **全项目 QA**：请求指向整个项目、持续门禁、发版或定期体检时，条件加载 `references/full-qa.md`；范围不明确时先向用户确认。

## 六阶段思考框架

`SKILL.md` 用六个关注区组织 QA 思维，而不是一条必须顺序走完的流水线：

1. **理解变更要做什么**：先重建 oracle，区分 bug fix 与 new requirement，建立本次变更的 commitment list；没有权威需求时明确标为推断。
2. **按风险规划验证深度**：预算随风险收敛，不为小 diff 追求全量覆盖。
3. **取真证据**：PASS/FAIL 必须来自亲历证据——跑过的命令、看到的输出、复现的行为，或能直接证明结论的源码/SQL 检查；不接受「看起来对」、未运行的测试或转述结论。
4. **校准判定**：四种结果与唯一 `Overall Status:`。
5. **报告可行动**：唯一硬格式是 `Overall Status:` 行；其余结构由沟通需要决定。
6. **收尾**：残余风险、environment-needed 交接、修复 handoff 与可选的 `.qa/` 沉淀。

后续证据推翻前面的结论时，应回到任一关注区修正，而不是为了「走完流程」保留旧判断。

## 判定与报告契约

- 四种判定：`PASS`、`FAIL`、`BLOCKED`、`NEEDS_HUMAN_REVIEW`。
- 一份 QA 恰好一行 `Overall Status:`，取最坏子结果：任一 required FAIL 则整体 FAIL；没有 FAIL 但有未解决的 BLOCKED / NEEDS_HUMAN_REVIEW 时整体取该项，而不是 PASS。
- `BLOCKED` 表示「无法验证」且已穷尽替代路径；`NEEDS_HUMAN_REVIEW` 表示「已验到证据，但正确性取决于业务/安全/设计判断」。
- 报告要把 required behavior failure 与 evidence gap、可选修复建议分开；缺失队列、租约、框架或抽象本身不构成 `FAIL`。

## 预算阶梯与 facet 编排

- **Lightweight（小 diff / 低风险默认）**：单 session；不派 `qa-facet`，不跑全项目套件，不追求全量覆盖。
- **Standard（普通任务）**：覆盖 commitment list、关键边界/错误路径和相关回归控制。
- **Deep（高风险 / 多面向）**：才增加更重的检查或有界 facet。

`qa` 默认不拆。只有风险确实值得并行时才派只读 `qa-facet`；每个 prompt 必须给出 facet、scope、oracle/commitments、out-of-scope、budget/stop condition。facet 必须及时返回结构化的 `QA_FACET_RESULT`，证据不足时返回 `BLOCKED` / limits，不能开放式探索。派发不可用、超时或返回不完整时，`qa` 要么串行补验，要么把该面向标为 `BLOCKED` / limits；不得在没有证据时替 facet 判 PASS。

## 机制边界

`qa` 的只读不是散文约定，而是 `qa-skill/agents/qa.md` 里的 opencode permission：

- `edit`：`"*": deny`，仅 `.qa/**` 允许写入（仅当项目已有 `.qa/`）。
- `webfetch` / `websearch`：deny。
- `bash`：默认放行，但拒绝 `git commit/push/reset/checkout/clean` 与 `npm/pnpm/yarn/pip install`。
- `task`：默认拒绝，仅允许 `qa-facet`。

`qa-skill/agents/qa-facet.md` 是 `mode: subagent`、`hidden: true` 的只读 worker：`edit: deny`、`task: deny`，同样禁网与安装。它不能编辑、不能安装、不能再委托，只返回 facet 结果。

仍需靠调用方自觉的部分：修复前询问用户、1–2 轮修复上限、environment-needed 的接单与环境搭建。报告自带 handoff 句是为了提高这些动作的触发率，不是机制强制。

## 条件加载的参考

| 参考 | 何时加载 |
|---|---|
| `references/using-qa.md` | 开发 agent 需要调用 QA 并驱动修复→复验闭环时 |
| `references/full-qa.md` | 全项目 QA、持续门禁、发版门禁、定期体检 |
| `references/qa-memory.md` | 项目已有 `.qa/` 跨 run 记忆时 |

普通 bounded QA 不加载 `full-qa.md`。`.qa/` 是 opt-in：没有 `.qa/` 时 QA 不得静默创建，只能在本次 run 结束时询问一次；创建后 QA 可读写 `.qa/**` 并沉淀客观用例、团队约定来源与环境配方。

## 全项目模式的边界

`full-qa.md` 是普通 bounded QA 之上的一层入口：按项目自然边界切分单元，每个单元当 bounded QA 跑六阶段，再收口为覆盖与风险。退出判据是「切分完整 + 每个单元有明确交代（验过 / 无验证依据 / BLOCKED / 未覆盖），没有静默漏切」。无行为 oracle 的单元标为「无验证依据」，不退化成 Code Review。

## 相关测试

`tests/qa-report-scope-boundary.test.mjs` 用文本断言锁住当前报告边界：required behavior failure 与 evidence gap/可选修复分开、缺失机制本身不判 `FAIL`、handoff 与 facet 契约仍然存在。它是本仓停更期间仍应保持全绿的最小回归。

## 相关页面

- [仓库总览与现状](../overview.md)
- [快速开始](../quickstart.md)
