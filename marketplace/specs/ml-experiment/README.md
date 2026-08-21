# ML Experiment (Python)

Python 实验型项目的编码规范集：重清晰可复现，不搞过度工程。

装进项目后 spec 落在 `.trellis/spec/`，由 Trellis 在对应阶段按需读取。

---

## 五层规范

| 层 | 管什么 | 主要文件 |
|---|---|---|
| [code](./code/index.md) | Python / 脚本 / notebook 怎么写、提交前查什么 | `python-and-scripts.md`、`commit-checklist.md` |
| [data](./data/index.md) | 数据格式与落盘、取数通道与安全、时间穿越判据 | `data-format.md`、`db-access.md`、`time-leakage.md` |
| [docs](./docs/index.md) | 写给人看的东西怎么写、过程记录与报告落在哪 | `frontmatter.md`、`writing-style.md`、`trace-and-report.md` |
| [experiment](./experiment/index.md) | 实验目录结构、留痕、可复现、保密红线 | `scaffold-and-docs.md`、`reproducibility.md`、`confidentiality.md` |
| [guides](./guides/index.md) | 动手前的思考清单（复用、跨层） | 两份 thinking guide |

---

## 这套 spec 的几条主张

| 主张 | 出处 |
|---|---|
| 保密是红线，凭据与 PII 进 git 即视同泄漏 | [experiment/confidentiality.md](./experiment/confidentiality.md) |
| 没写清「用了哪份数据」的结果不算留痕 | [data/index.md](./data/index.md)、[experiment/reproducibility.md](./experiment/reproducibility.md) |
| 静默失败是最贵的失败——对不上就抛 | [code/python-and-scripts.md](./code/python-and-scripts.md) |
| 一次性分析和入库脚本不放同一个地方 | [code/python-and-scripts.md](./code/python-and-scripts.md) |
| 评测口径必须在跑第一个正式实验之前定下 | [experiment/index.md](./experiment/index.md) |
| 文档表格为主、说人话、每个数字带口径 | [docs/writing-style.md](./docs/writing-style.md) |

## 产物落点

| 目录 | 放什么 | 进 git |
|---|---|---|
| `docs/traces/{日期}/` | 过程记录 Markdown，按天 | 是 |
| `docs/reports/{task}/` | 结果报告 HTML，按任务 | 是 |
| `tmp/analysis/{task}/` | 一次性分析脚本与中间产物 | 否 |
| `scripts/` | 复现步骤里会出现的脚本 | 是 |
| `data/` | 实验数据（`data/samples/` 例外） | 否 |

---

## 装进项目

```bash
trellis init --registry 'gh:lkastar/trellis-specs/marketplace#master' -t ml-experiment
```

## 装完之后要改的

这套 spec 是**起点不是终点**，落地前至少过这几处：

| 位置 | 要填什么 |
|---|---|
| [data/db-access.md](./data/db-access.md) 通道登记表 | 本项目实际用哪个网关 / 数仓、各自的行数上限与时效 |
| [data/db-access.md](./data/db-access.md) 硬性过滤口径 | 本业务的测试账号、软删、无效主体判定条件 |
| [experiment/scaffold-and-docs.md](./experiment/scaffold-and-docs.md) 目录树 | 实验有别的形状就按实验来，但「哪类东西住哪」别改 |
| [code/python-and-scripts.md](./code/python-and-scripts.md) 依赖与环境 | Python 版本、包管理器（默认 uv）、远端训练环境 |
| [docs/frontmatter.md](./docs/frontmatter.md) `author` | 团队里那份唯一的开发者标识 |

规范靠**实测证据**生长：踩到一次坑、定下一条口径，就带着数字 + 口径 + 日期回写到对应文件。没有证据的「最佳实践」不进 spec——它挡不住下一次犯错。
