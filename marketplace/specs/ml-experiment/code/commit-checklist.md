# 提交前检查

> 每次 commit 前过一遍，任一不过就别提。前四条是保密/留痕红线，后面是工程卫生。

1. **无凭据/内网信息**：diff 里没有 API key、网关地址、内网 host、连接串、`.env.local`。（详见 [confidentiality.md](../experiment/confidentiality.md)）
2. **无大文件/数据**：全量 `data/*` 和模型权重没被误加（`git status` 确认，仓根 `.gitignore` 已忽略 `data/` 但别全指望它）。**只有 `data/samples/` 和 `results/` 里的小体积产物进 git。**
3. **无用户隐私**：真实 userId / 手机号 / 用户内容不明文入库；数据已脱敏，再扫一眼没有 PII 回流。
4. **notebook 已清输出**：`notebooks/` 提交前清运行输出（最易被忽略的泄漏点）。
5. **该入库的真的入库了**：改完口径跑一次 `git status`，**确认动过的文件确实出现在里面**。
   ⚠️ 上层 `.gitignore` 里的**裸文件名模式**（`config.py`、`secrets.py` 这类，本是给凭据写的）**匹配任意层级**——子目录里任何同名文件都会被静默吞掉，全程没有报错。需要入库就在本目录的 `.gitignore` 里写反选（深层规则后生效），别去动上层那条。用 `git check-ignore -v <文件>` 查是哪条规则吃的。
6. **lint 与单测过**：`uv run ruff check .` 与 `uv run ruff format` 都跑过，`uv run pytest` 无失败（仓里还没有用例时它返回 exit 5，属正常，一旦有用例就必须全绿）。
7. **无调试残留**：没有 `print` 调试、注释掉的大段代码、临时 hack、写死的临时路径。
8. **交付前自查**：文档改动自己从头读一遍，读顺、无歧义、前后对得上再交。
9. **提交信息简洁**：一行 `type(scope): 一句话说清做了什么`（必要时最多再补 1~3 条短 bullet）。不写长段落、不堆指标、不复述 diff。别用 `update` / `fix` / `wip` 这类无信息量的。

## 分支与提交粒度

- 一次 commit 一件事，别把造数、训练、文档改动混在一个提交里。
