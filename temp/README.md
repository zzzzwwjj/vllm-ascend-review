# temp — 检视意见归档与规则总结

这里是 `zzzzwwjj` 在 `vllm-project/vllm-ascend` 近三个月（2026-09-16 ~ 2026-12-16）的检视意见归档，以及从中总结出的规则。**待确认（check）后再决定是否并入 agent-review 知识库。**

## 文件

| 文件 | 内容 |
|---|---|
| [review-rules-2026-09-16_2026-12-16.md](review-rules-2026-09-16_2026-12-16.md) | 规则总结（8 组 24 条规则），每条带证据链接 |
| [review-comments-2026-09-16_2026-12-16.md](review-comments-2026-09-16_2026-12-16.md) | 全部有效意见（130 条），按时间排序、含链接 |
| [review-comments-2026-09-16_2026-12-16.json](review-comments-2026-09-16_2026-12-16.json) | 原始数据（含 PR 号、文件路径、行号、时间、链接） |

## 采集口径

- 账号：`zzzzwwjj`；仓库：`vllm-project/vllm-ascend`；时间窗：2026-09-16 ~ 2026-12-16（近三个月）。
- 先按 `reviewed-by:zzzzwwjj` 检索出被检视的 PR（573 个），再逐 PR 拉取：
  - 逐行 review comments（`pulls/{n}/comments`）
  - PR 评论（`issues/{n}/comments`）
  - review 正文（`pulls/{n}/reviews`）——该时间窗内**全部为空**，所以规则素材基本来自逐行评论。
- 数据抓取时间：2026-12-16T08:07:28.828Z。
- 排除：机器人命令（`/nightly`、`/cherry-pick`、`/rerun` 等，7 条）与纯附和（"ditto" 等，12 条）。
- 原始 149 条 → 有效 **130 条**，覆盖 81 个 PR。

## 提醒

- 规则是按我（agent）的阅读归纳，措辞与归并可能有偏差；**请以你（zzzzwwjj）的判断为准**，确认后再决定要并入哪些到 `agent-review` 知识库、以及要不要改写成 L1/L2 规则条目。
- 由于 review 正文为空，规则素材只有逐行评论，可能漏掉只在对话里口头表达过的标准。
