# trellis-spec

自建的 [Trellis](https://docs.trytrellis.app) spec 模板仓库（marketplace registry）。

## 模板

| id | 内容 | 适用 |
|---|---|---|
| [`ml-experiment`](./marketplace/specs/ml-experiment/README.md) | 编码 / 数据 / 文档 / 实验 / 思考指南五层规范 | Python 实验型项目（取数 → 造数 → 训练 → 评测 → 报告） |

## 用

```bash
trellis init --registry 'gh:lkastar/trellis-specs/marketplace#master' -t ml-experiment
```

spec 落到项目的 `.trellis/spec/`。registry 源指向**装着 `index.json` 的那个目录**；本仓默认分支是 `master`，而 CLI 默认按 `main` 取，所以 `#master` 不能省。

装完照模板 README 的「装完之后要改的」逐条改成本项目的口径——默认模板是起点不是终点。

## 加模板

```
marketplace/
├── index.json                 # 清单，加模板要在 templates 里加一条
└── specs/<id>/                # 模板目录，内含 README.md + 各层目录
```

`index.json` 每条要有 `id` / `type: "spec"` / `name` / `description` / `path` / `tags`；`path` 必须和目录实际位置一致。加完本地验一遍：

```bash
trellis init --registry 'gh:lkastar/trellis-specs/marketplace#master' -t <id>
```
