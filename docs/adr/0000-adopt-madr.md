---
status: accepted
date: 2026-12-20
deciders: [浩文]
consulted: []
informed: []
---

# Adopt MADR 4 for architecture decisions

## Context and Problem Statement

本仓在 2026-12-20 之前没有 `docs/adr/`，也没有可迁移的历史 ADR。设计取舍散落在 `docs/` 的阶段汇报、实验与回归结果中，读者无法区分「当时试过什么」和「现在仍然成立的决定」。仓库已停更，治理任务只要求最小补齐，不重构历史文档。

Mylords 的 ADR-0015 已决定：项目仓库统一用 MADR 4，根目录 `AGENTS.md` + `docs/adr/`，`0000` 固定记录格式本身；个人名下仓库的记忆随仓库提交（ADR-0021）。

## Decision Drivers

* 决策跟着仓库走，clone 即得，不依赖云端或会话记忆。
* 只用 Markdown，不引入服务、构建步骤或 npm 依赖。
* 编号稳定；接受后不改正文，用新 ADR 取代旧 ADR。
* 停更仓的改动要小：只补格式、索引与采用记录，不追溯旧文档。

## Considered Options

* MADR 4
* Nygard 模板
* 保持现状（没有 ADR，继续把决定写在实验文档里）

## Decision Outcome

Chosen option: "MADR 4", because 它用 Markdown + frontmatter 表达状态、日期、决策者与取舍，文件即记录；本仓只需要索引、模板和一条采用记录，不新增工具。

落地范围：

* 新增 `docs/adr/README.md`（索引 + 现状盘点）、`template.md`、本记录。
* 不把 `docs/` 中的历史设计/实验文档追认或迁移为 ADR。
* 本仓没有 `tools/adr.mjs`，索引手工维护；停更期间不引入自动编号脚本。
* `0001` 及以后只在仓库恢复开发、出现真实取舍时新增。

### Consequences

* Good, because 人和 agent 都能直接读写，diff 清楚，clone 即得。
* Good, because 明确区分了历史资料与仍然有效的决策，避免把实验结论当现行流程。
* Bad, because 索引需要手工同步；ADR 数量增长后容易漂移。
* Bad, because 停更仓目前只有格式记录，没有可参考的业务决策正文。

## Pros and Cons of the Options

### MADR 4

* Good, because 字段可机读，状态与取代关系明确。
* Good, because 与 Mylords 其他项目仓库的格式一致。
* Bad, because 需要人工维护编号和索引。

### Nygard 模板

* Good, because 更短。
* Bad, because 缺少状态、决策者与取代关系的标准字段，跨仓不一致。

### 保持现状

* Good, because 零改动。
* Bad, because 历史实验与现行决定继续混在一起，下一个读者仍要猜。

## More Information

* 上游约定：Mylords ADR-0015「决策编号与 MADR 对齐」；个人仓记忆归属见 Mylords ADR-0021。
* 项目记忆入口：[`../../AGENTS.md`](../../AGENTS.md)
* 本仓验证基线：`node --test tests/qa-report-scope-boundary.test.mjs`（2026-12-20：2 pass / 0 fail）。
