# 文档规约（docs）

> 这一层管**所有写给人看的东西**怎么写：实验文档、分析报告、调研结论、任务规划产物（`prd.md` / `design.md` / `implement.md`）、AI 的过程记录。
> `experiment/scaffold-and-docs.md` 管**哪些文档存在、各自写什么内容**；本层管**怎么写、写到哪、长什么样**。

---

## 本层文件

| 文件 | 内容 | 何时读 |
|------|------|--------|
| [frontmatter.md](./frontmatter.md) | 文档头 YAML frontmatter：适用范围（trace / 报告 md / 任务规划三处）、必填字段、口径怎么写 | 新建 trace、报告或任务规划文档前 |
| [writing-style.md](./writing-style.md) | **表格为主**、**说人话**、结论前置、每个数字带口径、反例清单 | 写正文、写报告、写 spec 前 |
| [trace-and-report.md](./trace-and-report.md) | 过程记录进 `docs/traces/`、结果报告出 `docs/reports/`（HTML，走 dataviz）、两者的分工与命名 | 开始一次探索/实验时，出结果时 |

相关层：[experiment](../experiment/index.md)（目录结构与各文档写什么）、[data](../data/index.md)（数字的口径从哪来）。

---

## 三句话总纲

1. **过程产物带 frontmatter**（trace、报告 md、任务规划三处）：没有日期、作者、口径的数字，半年后等于没有数字。
2. **表格承载内容，散文只做连接**；能上表的一律上表，说人话，不堆标识符。
3. **过程进 `docs/traces/`，结果进 `docs/reports/`（都进 git），一次性分析留在 `tmp/analysis/`（不进 git）；正式文档归用户**——AI 不直接改 `README.md` / `JOURNAL.md` / `RESULTS.md` / `PLAN.md`。
