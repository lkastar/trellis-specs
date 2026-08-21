# 编码规约（code）

> 实验项目，重清晰可复现，不搞过度工程（YAGNI）。这一层规定 Python 脚本、notebook 的写法和提交前检查。
> 下文出现的路径都是**示例**，说明的是「怎么分」而不是「必须叫这个名」；照着分，名字随实验定。

---

## 本层文件

| 文件 | 内容 | 何时读 |
|------|------|--------|
| [python-and-scripts.md](./python-and-scripts.md) | Python 风格、依赖管理（uv）、**分析脚本 vs 入库脚本**、**新建目录前先规划结构**、**CLI 只给入口 + 入口只做分发**、pytest 与变异敏感断言 | 写脚本、写 notebook、建新目录前 |
| [commit-checklist.md](./commit-checklist.md) | 提交前逐条自查（保密 + 大文件 + lint + 交付自查） | 每次 commit 前 |

相关层：[experiment](../experiment/index.md)（实验组织与留痕）、[data](../data/index.md)（数据格式与取数安全）、[docs](../docs/index.md)（文档与报告怎么写）、[guides](../guides/index.md)（改动前的思考清单）。

---

## 一句话总纲

优先 stdlib 与已装依赖；加新依赖前先确认真的省不掉。一次性的分析代码去 `tmp/analysis/{task}/`，要复现的逻辑才进 `scripts/`；要建新目录先把结构规划出来再动手。参数在**模块入口**外置（env/argparse），子模块不挂 CLI，不硬编码。凭据只走 env（见 [confidentiality.md](../experiment/confidentiality.md)）。
