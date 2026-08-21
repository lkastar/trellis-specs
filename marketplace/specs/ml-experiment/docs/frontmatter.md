# 文档头 frontmatter

> **适用范围（只此三处，硬性）**：`docs/traces/` 下的记录、`docs/reports/` 下的 `.md`、任务目录 `.trellis/tasks/*/` 下的规划产物。
> **不适用**：HTML 报告（用页面顶部的报告头代替，见 [trace-and-report.md](./trace-and-report.md)）、spec 自身、仓库正式文档（`README` / `PLAN` / `PROBLEM` / `JOURNAL` / `RESULTS` 那几份，它们有自己的固定结构）。
>
> 为什么这三处要：它们是**过程产物**，量大、分散、由 AI 批量产出。没有日期、作者、口径的数字半年后不可采信；`task` / `tags` 又是把一次任务的 trace、报告、结论串起来的唯一检索入口。

---

## 最小必填（适用范围内的文档）

```yaml
---
title: 曝光口径与样本规模摸底          # 一句话说清这份文档是什么，不用文件名凑数
date: 2026-08-17                     # 数据快照日期（不是写作日期；两者不同见下）
author: <开发者标识>                  # 团队内唯一的人名标识，AI 代笔同样署此名
type: trace                          # 见下表
---
```

| 字段 | 必填 | 写法 |
| --- | --- | --- |
| `title` | 是 | 一句话，读者只看这行就知道该不该打开 |
| `date` | 是 | **数据快照日期**。与写作日期不同则两个都写：`date` 放快照日，另加 `written: YYYY-MM-DD` |
| `author` | 是 | 取项目里那份唯一的开发者标识（用 Trellis 时是 `.trellis/.developer` 的 `name`）。AI 代笔署同一个名，不另立作者 |
| `type` | 是 | `trace`（过程记录）/ `report`（分析、调研、评测报告）/ `doc`（长期文档：README、设计、口径说明）/ `plan`（任务规划产物） |

## 有数字就必填的两项

只要文档里出现任何实测数字（规模、指标、比例），下面两项就是硬性：

| 字段 | 写法 | 例 |
| --- | --- | --- |
| `source` | 数据源，到**实例 / 库 / 表**一级（或文件路径 + 快照日）；多源逐条列 | `- <网关> <库>.<表>`<br>`- data/dataset-v2/（2026-08-10 快照）` |
| `scope` | 口径：硬性过滤 + 时间窗 + 时区 + 「一行」是什么 | `排测试账号 / 真人 / 2026-07-01~07-31 CST / 一行 = 一次曝光` |

口径超过两三行就单开一节，`scope` 写 `见正文「口径」一节`。同名指标不同口径必须分列或分行（见 [writing-style.md](./writing-style.md)）。

## 按需字段

| 字段 | 什么时候写 |
| --- | --- |
| `task` | 属于某次任务时写，取 trace 的 `{task}` 字段，**逐字一致**——它是把 trace、报告、结论串起来的键 |
| `tags` | 便于检索的关键词，2~5 个 |
| `status` | 长期文档写：`draft` / `final` / `superseded` |
| `supersedes` / `superseded_by` | 报告被后续版本替代时，两边互指，并注明差异在哪一节 |
| `related` | 相关文档路径（前一天的 trace、配套报告、任务目录） |

---

## 三类文档的完整示例

**trace**（过程记录，见 [trace-and-report.md](./trace-and-report.md)）：

```yaml
---
title: 曝光口径与样本规模摸底
date: 2026-08-17
author: <开发者标识>
type: trace
task: 曝光口径
tags: [埋点, 样本规模]
source:
  - <数仓> <库>.<埋点事件表>
scope: 排测试账号 / 真人 / 2026-07 CST / 一行 = 一次曝光
---
```

**report**（分析 / 调研 / 评测，正文为 HTML 时同样在配套 `.md` 里写这段）：

```yaml
---
title: 三种序列建模方案离线对比
date: 2026-08-17
written: 2026-08-19
author: <开发者标识>
type: report
task: 序列方案选型
source:
  - data/dataset-v2/（2026-08-10 快照）
scope: 六折 rolling-origin / 评测窗 7 天 / 指标为 Recall@50
status: final
related:
  - docs/traces/2026-08-17/01-序列方案选型-实验.md
---
```

**plan**（`.trellis/tasks/*/` 下的 `prd.md` / `design.md` / `implement.md`）：`title` + `date`（写作日期即可）+ `author` + `type: plan` + `task`。这类文档不含实测数字时不必写 `source` / `scope`。

---

## 别做的事

- 别把 frontmatter 写成套话：`title: 分析报告`、`scope: 全量数据` 这种等于没写。
- 别只在正文开头用一张表复述 frontmatter——**写一次就够**，重复两遍必然有一份先过期。
- 别在 frontmatter 里放会变的结论（"结论：方案 A 更优"）。结论写正文第一句，frontmatter 只放定位信息。
- 别省 `date`。"最近拉的数"不是日期。
