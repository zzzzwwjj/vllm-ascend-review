# 迁移交接手册（HANDOVER）

> 给接手的新环境 / 另一个 agent。目标：把「vLLM-Ascend 待我检视」这个**定时任务**（看板自动更新）
> 从旧环境整体迁到新环境，并让新 agent 能独立、连续地跑下去。
>
> 先读本文件；再按需读 `RUNBOOK.md`（逐期操作手册，最权威）、`docs/RULES.md`（看板口径与判定标准）、
> `docs/REVIEW-RULES.md`（检视规则总览）。`docs/MIGRATION.md` 是「换账号/换仓库复刻看板」，与本文不同。

交接时点：**2026-12-23 08:20（Asia/Shanghai）**（首次迁入 Windows 环境）。
**第二次交接（迁出）时点：2026-12-26 11:00（Asia/Shanghai）**：本机 Windows 计划任务已**停用**，等待迁往其他环境。

---

## 0. 一句话说明

每个**工作日 08:00 / 13:00 / 18:00** 与**周末 13:00**（Asia/Shanghai）执行一期更新：
采集 `vllm-project/vllm-ascend` 新的待我（`@zzzzwwjj`）检视 PR → 按检视规则库（上游 `.github/agent-review` + 本地补充规则）由子代理精读 → 发布静态看板到 `zzzzwwjj/vllm-ascend-review`（GitHub Pages）→ 汇报一行统计。
同时处理看板 issue 的批注 / 提醒 / 刷新 / 回复 / 完成检视。

- 服务账号：`zzzzwwjj`
- 上游仓库：`vllm-project/vllm-ascend`
- 站点仓库：`zzzzwwjj/vllm-ascend-review`（public，分支 `main`，GitHub Pages）
- 站点：https://zzzzwwjj.github.io/vllm-ascend-review/
- 高优检视：https://zzzzwwjj.github.io/vllm-ascend-review/?hl=1

> **当前状态（2026-12-26）**：本机（Windows，`D:\workspace\vllm-ascend-review`）的两个计划任务
> `vllm-ascend-review-weekday` / `vllm-ascend-review-weekend` 已 **Disabled**，不再自动触发。
> 迁到新环境后按 §8 重建定时任务；**不要在本机与新环境同时启用**。

---

## 1. 迁出时的状态快照（用于连续性核对）

> 下表为 **2026-12-26 11:00** 迁出时点（最后一次成功运行：2026-12-25 18:00，期次 `2026-12-25-1804`）。

| 项 | 值 |
|---|---|
| `state/state.json` → `last_run_at` | `2026-12-25T10:04:31.945Z` |
| `state.json` → tracked PR | 2070 |
| 已发布期次 | 77 期（当前 `2026-12-25-1804`） |
| 网站数据库 PR 总数 | 2032（`manifest.totals.prs`；与 tracked 的差是早期跟踪但未进任何期的记录） |
| 已精读 PR | 992（deep 935 + 简单检视 light 57） |
| 未精读（只在列表） | 1040 |
| 主页高优先处理 | 21（`out/data/db/highlights.json` 过滤 merged/closed/draft 后的 active 数） |
| `state/marks.json` 完成检视标记 | 69 |
| `state/lessons.json` 检视规则 | 5 条（lesson-001~005） |
| 知识库 | 28 文件 = 上游 26 + 本地 overlay 2；每期重新同步 |
| CODEOWNERS | `sha=16f7adc7…`（每期重新抓，会变） |
| 最近发布 commit | `b59d16fb`（`chore: review board update (53 files)`） |
| Node | v24.22.3（DSH 自带运行时；需要能跑 ESM + 内置 `fetch`；v20+ 即可） |

> `state/` 是唯一权威状态；`out/data/db` 是发布产物（由 `render.mjs` 从 `state/` 生成）。迁移时两者都要带，以 `state/` 为准。

---

## 2. 需要搬到新环境的东西

工作目录约定：本机为 `D:\workspace\vllm-ascend-review`（脚本里多处用相对路径 / `ROOT`，**保持这个目录名最省事**；若改名需检查 `scripts/*.mjs` 中 `ROOT` 的解析）。旧环境（Linux）为 `/workspace/project/vllm-ascend-review`。

整个目录约 13 MB，**不是 git 仓库**（本机到 github.com 不可达，没有 `git clone/push`）。直接拷目录：

| 路径 | 说明 | 是否必须 |
|---|---|---|
| `RUNBOOK.md`、`config.json` | 操作手册 + 配置（`user`、上游/站点仓库、窗口、`deepReview.topN=20`） | 必须 |
| `scripts/` | 全部脚本（见 §3） | 必须 |
| `state/` | 权威状态（`state.json`、`feedback.json`、`highlights.json`、`marks.json`、`lessons.json`、`editions.json`、`published.json`、`processed-comments.json`） | **必须**（丢了会续不上：重复期次/重复检视） |
| `work/agent-review-local/` | 本地补充规则 overlay（`L1/principles.md`、`L1/reviewer-rules.md`），上游同步会清空 `work/agent-review/`，所以本地规则必须放这里 | **必须** |
| `docs/` | RULES / REVIEW-RULES / OPERATIONS / MIGRATION / HANDOVER | 必须 |
| `out/` | 已发布快照（可重建，但带上便于对比与 `state/published.json` 增量一致） | 建议 |
| `work/agent-review/` | 上游 KB 同步结果（28 文件）；每期 `fetch-agent-review.mjs` 会重建 | 建议带（或重同步） |
| `work/reviews/` `work/deep/` `work/deep-input.json` `work/queue.json` `work/rebuild*` `work/refresh.json` `work/replies-new.json` `work/feedback-new.json` `work/codeowners-meta.json` `work/pages-url.txt` `work/review-history.json` | 每期临时物（`work/reviews`、`work/deep` 每期清空重建；`work/rebuild` 是临时重审数据；`work/review-history.json` 是 9 月~12 月检视意见归档的抓取缓存） | 可带可不带 |
| `scheduler/` | 本机 Windows 定时任务脚本（`prompt.md`、`run-review.ps1`、`register-tasks.ps1`）；迁到新环境后按 §8 重建，可参考 | 建议带 |
| `.secrets/gh_token` | PAT，**单独安全搬运**（如 `scp`/密码管理器），权限 600；**绝不放进任何公开仓库 / out/ / 日志** | 必须 |
| `.secrets/local_model_key` | 本地模型端点（`http://80.48.33.146:1999/v1`，模型 `dsv41`）的 API key；仅本机 BYOK 用，**单独安全搬运** | 仅本机需要 |

依赖与网络：
- Node.js（v24 上运行过）；无需 `npm install`（脚本全用 Node 内置模块 + 全局 `fetch`）。
- 需要能访问 `api.github.com` 与 `*.github.io`（发布走 GitHub REST API / Git Data API，不走 git）。
- 不需要访问 `github.com` 网页（本机不可达；`fetch-file.mjs` 也是走 `api.github.com` 读 blob）。
- 本机代理：`HTTP_PROXY`/`HTTPS_PROXY=http://127.0.0.1:3128`；访问本地模型端点 `80.48.33.146:1999` 需绕过代理（`NO_PROXY` 加该 IP，或 `curl --noproxy '*'`）。

Token 权限（fine-grained PAT，作用域=站点仓库 `zzzzwwjj/vllm-ascend-review`）：
- `Contents: Read and write`（发布、读 manifest、页面内写 `marks.json`）
- `Issues: Read and write`（看板反馈 issue：读评论、发回复、合并线程、关 issue）
- `Administration: Read and write`（首次自动建仓库；仓库已存在时可不用）
- `Pages: Read and write`（开启 Pages、读 build 状态）
- 对上游 `vllm-project/vllm-ascend`：`Public repositories (read-only)` 或 public 只读即可。
- 或 classic PAT 勾 `repo`（+ `workflow` 不需要）。

---

## 3. 目录与脚本速查

```
vllm-ascend-review/
├── RUNBOOK.md            逐期操作手册（最权威；每步命令 + 分支处理）
├── config.json           账号/仓库/窗口/精读数量上限等配置
├── .secrets/gh_token     PAT（永不发布）
├── .secrets/local_model_key  本地模型端点 API key（仅本机 BYOK，永不发布）
├── scripts/              采集/精读输入/渲染/发布 等脚本（见下表）
├── state/                权威状态
├── work/
│   ├── agent-review/         上游知识库同步结果（每期重建）
│   ├── agent-review-local/   本地补充规则 overlay（principles/reviewer-rules）→ 每次同步后覆盖进 agent-review
│   ├── deep/<n>.json         本期每个 PR 的精读输入（元数据 + owned 文件 patch + kb.domains）
│   ├── reviews/<n>.json      子代理产出的精读结论（每期清空重建）
│   └── queue.json / deep-input.json / refresh.json / replies-new.json / rebuild/ …
├── scheduler/            本机 Windows 定时任务脚本（prompt.md / run-review.ps1 / register-tasks.ps1）
├── logs/                 定时任务运行日志（run-<时间戳>.log、copilot/）
├── docs/                 规则、运维、迁移、交接文档
└── out/                  发布产物（站点根）：index.html app.js app.css data/db/** docs/** runs/**
```

| 脚本 | 作用 |
|---|---|
| `fetch-agent-review.mjs` | 同步上游 `.github/agent-review/` → `work/agent-review/`，随后把 `work/agent-review-local/` 覆盖进去（日志 `local overlay applied`、`synced 28 files`） |
| `refresh-states.mjs` | 刷新 `state.prs` 的 PR 状态 / mergeStateStatus / review 状态等 |
| `sync-review-status.mjs` | 把 GitHub 上我的检视同步为 `marks`；请求晚于检视则清标记；已完成请求回复并关闭 |
| `refresh-edition-stats.mjs` | 重算各期状态统计与色点 |
| `merge-threads.mjs` | 合并同一 PR 的重复 issue（内容合并到 canonical，dup 关闭并留指针） |
| `ingest-feedback.mjs` | 处理看板 issue 评论：批注蒸馏 lessons / 作者回复 → `work/replies-new.json` / 刷新请求 → `work/refresh.json` / merged·closed·draft 请求拒绝 |
| `collect.mjs` | 采集新 PR（窗口 = 上次运行 → 现在；请求优先；`deepReview.topN=20`）；写 `work/queue.json`、`work/deep-input.json`、`work/codeowners-meta.json`；抓 CODEOWNERS 判责任田 `owned` |
| `split-deep.mjs` | 把 `work/deep-input.json` 拆成 `work/deep/<n>.json`（清空重建），并算每个 PR 命中的 `kb.domains` |
| `validate-reviews.mjs` | **必跑**：校验 `work/reviews/*.json`（字段、长度、`logic`、rules 存在性） |
| `render.mjs` | 建 `out/`（页面、edition、prs 分片、detail、manifest/totals、docs、docs/agent-review 快照、runs 跳转页、README）；**不建 search.json** |
| `build-search-index.mjs` | 建 `out/data/db/search.json`（render 后手动跑） |
| `test-app.mjs` | 无头烟雾测试（首页/历史/结构化页渲染、首页统计） |
| `publish.mjs` | 单 commit 发布 `out/` → 站点仓库（Git Data API）；跳过未变文件；token 泄漏扫描；成功后更新 `state/published.json`；`--dry-run` 可预览 |
| `fetch-file.mjs` | 子代理核对 head 代码：`node scripts/fetch-file.mjs <path> <sha> [--lines a-b|--at N --context 15]`（走 REST，需 token） |
| `collect-prs.mjs` | 应急/重审：`--numbers a,b,c` 抓单个 PR 最新数据 → `work/rebuild/<n>.json` |
| `apply-review-update.mjs` | 原地更新某 PR 的 review（不换期；重审/回复后结论变化时用） |
| `reply-feedback.mjs` | 把回应写回 `state/feedback.json`（ack）并可选 `--comment` 发到 issue |
| 其余（一次性/辅助） | `collect-backlog.mjs`、`build-backlog-edition.mjs`、`db-query.mjs`、`db-migrate.mjs`、`migrate-*.mjs`、`backfill-head-sha.mjs`、`apply-rebuild.mjs`、`apply-refresh.mjs`、`rebuild-plan.mjs`、`lib.mjs`、`app.client.js`、`app.css` |

数据模型要点：
- `out/data/db/manifest.json`：`current`、`editions[]`、`shards{<千位>:{v,count}}`、`details{...}`、`totals{prs,reviewed,deep,light,editions}`；页面按 manifest → edition → 分片 懒加载。
- 一个 PR 只属于一期；PR 在新一期被重审时会从旧期移出（`render.mjs` 处理）。
- `state/highlights.json`：高优清单（提醒/刷新请求产生；"完成检视"标记、已合入/关闭/草稿会被过滤出 active 列表）。
- `state/feedback.json`：`entries` 按 PR 分组，记录每条评论/请求及其 `ack`。
- `state/published.json`：已发布文件的 sha256，`publish.mjs` 增量判断；请勿手改。
- `state/state.json`：`prs`（每个 PR 的 seen/last_seen/状态等）；`last_run_at` 是采集窗口起点。

---

## 4. 每期执行流程（严格按顺序）

> 完整细节见 `RUNBOOK.md`；下面是与定时提醒相同的步骤 + 易错点。

```bash
cd /workspace/project/vllm-ascend-review
rm -rf work/reviews && mkdir -p work/reviews
node scripts/fetch-agent-review.mjs        # 同步 KB + overlay（期望：overlay applied 2 file(s)，synced 28 files）
node scripts/refresh-states.mjs            # 刷新 PR 状态（瞬时网络失败可重试）
node scripts/sync-review-status.mjs        # 检视同步为 marks
node scripts/refresh-edition-stats.mjs     # 重算各期统计
node scripts/merge-threads.mjs             # 合并重复 issue
node scripts/ingest-feedback.mjs           # 处理评论线程
node scripts/collect.mjs                   # 采集本期（请求优先 + 新增）
node scripts/split-deep.mjs                # 拆精读输入 + 算 kb.domains
# —— 派子代理精读（见 §5）；每批 4–5 个；写 work/reviews/<n>.json
node scripts/validate-reviews.mjs          # 必须 all valid（可只传本期 PR 号）
node scripts/render.mjs                    # 建库/页面（含 docs/agent-review 快照）
node scripts/build-search-index.mjs        # 重建搜索索引（render 不建，别漏）
node scripts/test-app.mjs                  # 烟雾测试（可选但建议）
node scripts/publish.mjs                   # 发布（会打印 committed <sha>）
```

随后做发布核验（见 §7），最后按 §4.1 汇报。

每步的失败处理：
- **瞬时网络错误**（`fetch failed` / `ConnectTimeoutError` / `UND_ERR_CONNECT_TIMEOUT` / 5xx）：本环境里 `refresh-states.mjs` 首跑、`publish.mjs`、Pages 分片拉取都出现过；**重试即可**。重试前确认没有半成品：`publish.mjs` 只在成功后才更新 `state/published.json`，所以先查仓库最新 commit 是否仍是上一期（未变=未提交）；`collect.mjs` 崩溃可能留下旧 `work/queue.json`，看它的 `generated_at` 是否为本轮时间，不对就重跑 collect。
- **`collect.mjs` 打印 `skip #<n>: fetch failed`**：该 PR 未进本期（也未写入 `state.prs`），下期会被重新命中；在汇报里明确报告，不要静默。
- **`sync-review-status` / `ingest-feedback` 报某 issue 找不到**：看 `work/replies-new.json` / `work/refresh.json` 与 `state/feedback.json`；issue 可能被 `merge-threads` 合并（见 §6）。
- **`apply-review-update` 找不到 detail/DB**：确认该 PR 在 `out/data/db/prs/<千位>.json` 里（已发布过）。

### 4.1 汇报格式（每期结尾）

固定一行：

```
本期新增 N / 请求 R / 精读 M（简单检视 L）/ 列表 K / 合并 D / 回复 X / 拒绝 Z / GitHub 已检视 G，站点 https://zzzzwwjj.github.io/vllm-ascend-review/
```

随后一张「执行情况」小表（每步结果）+ 结论分布 + 值得注意的 3–6 条（新 high/pushback、重复/堆叠/backport 关系、CI 根因等）。**失败步骤与错误必须报告**（含瞬时失败与重试结果）。

---

## 5. 子代理精读（提示词模板）

`split-deep.mjs` 后，把 `work/deep/*.json` 的 PR 按每批 4–5 个派给子代理（本环境用 DSH `subagent`，`cwd=/workspace/project/vllm-ascend-review`）。
**每个子代理只写自己那几个 `work/reviews/<n>.json`，不要创建子代理。**

把下面模板（按批替换 PR 列表与个别提醒）发给每个子代理：

```
你是 vLLM-Ascend PR 精读子代理，服务于 reviewer @zzzzwwjj。工作目录：/workspace/project/vllm-ascend-review。本期 YYYY-MM-DD HH:MM。

分配给你 N 个 PR：<列表>。全部有责任田文件 → mode 一律 "deep"；官方 CI 状态见 work/deep/<n>.json 的 ci.state，failure 的 tests 字段写明失败项。
（若有 owned 为空的 PR：→ 写 "mode":"light"，只读 L1/principles 与 PR 描述/元数据，结论写明「无我负责文件，由对应 code owner 深入检视」，logic 写简短版。）

## 必读（先读再动手）
1. work/agent-review/L1/principles.md —— 三步逻辑链（目的 → 实现 → 架构）：verdict 依据
   （目的不合理→pushback；实现丑陋→给具体更优方案；只能这样→要求 TODO + 向周边提诉求）。
2. work/agent-review/L1/checklist.md、work/agent-review/L1/reviewer-rules.md（L1#rb-*，28 条）。
3. work/deep/<编号>.json 里 kb.domains 命中的 L2/<domain>/checklist.md。

## 必须包含 logic 字段（看板展示）
logic.purpose ≤160字（目的+是否合理）、logic.implementation ≤200字（实现+更优方案）、
logic.architecture ≤200字（架构/周边诉求/TODO 日落）。verdict 与逻辑链一致。

## 要求
- 只评审 owned 文件；可 fetch 别人文件看调用方，但不评审非责任田文件。
- 每个 PR 以 work/deep/<编号>.json 为输入；核对 head 用 node scripts/fetch-file.mjs <路径> <head_sha> --lines a-b。
- rules 引用真实存在 ID（L1#... / L2-... / L1#rb-...），不要写 lesson-00X，≤10。
- intent 写清目的；summary ≤80字；禁止臆造；证据不足 confidence=low 并写「需要作者确认：…」。不要创建子代理。
- 每个 PR 约 8–14 次 fetch；大 PR（owned 多/文件多）只抽查关键 owned 并注明「未逐个核对」。
- 输出严格 JSON（字段一个都不能少）：

{
  "number": 12345,
  "verdict": "approve | look | pushback",
  "confidence": "high | medium | low",
  "summary": "≤80字",
  "intent": "≤120字",
  "focus": [{"file": "owned 文件路径（light 可写 PR 内文件并注明非我负责）", "point": "具体看什么"}],
  "logic": {
    "purpose": "≤160字",
    "implementation": "≤200字",
    "architecture": "≤200字"
  },
  "risks": [{"level": "high", "text": "MUST-FIX→high，SHOULD-FIX→medium，NIT→low"}],
  "tests": "一句话",
  "questions": ["要问作者的问题"],
  "recommend": "一句话行动建议",
  "mode": "deep | light",
  "rules": ["L1#xxx", "L2-exec#yyy"]
}

写完必须运行 node scripts/validate-reviews.mjs <编号...>，全部通过才算完成。
每完成一个立即落盘。最后汇报 verdict/confidence/mode、logic 字数、引用规则、fetch 的文件。
```

按情况追加的提醒（经验）：
- **cherry-pick / backport / 同系列 PR**（标题相似、文件集相同/包含）：让子代理核对关系（谁是主线、能否同时合、需谁先合、release note 各一份），写进 questions。
- **折叠/重复 PR**（owned patch 字节级相同、或分支含未合入依赖）：指出并给可执行建议（二选一/先合谁/等谁 rebase）。
- **CI “success” 但无实际测试**（只有 DCO/main/PR create 通过、其余 skipped）：子代理要核对 check-runs，evidence 不足要写明。
- **大 PR**（如 >100 文件、>50 owned）：只抽查 3–5 个关键 owned，must 注明「未逐个核对」。
- 提示词**可能被截断**（历史上多次）：如果发现示例 JSON 缺字段，立刻 `send_message` 补发完整模板；或直接把模板放短一点。

子代理完成后的收尾：
- 全部 `node scripts/validate-reviews.mjs <本期 PR 号...>` 必须 `all valid`（含 logic、字数、规则 ID 存在性）。
- 重审请求/回复导致要改旧 PR 结论：`node scripts/apply-review-update.mjs --pr <n>`（原地更新，不换期）。

---

## 6. 反馈、回复与高优检视

`ingest-feedback.mjs` 输出含义：
- `notes=N`：`@zzzzwwjj` 在 issue 里的批注 → 蒸馏到 `state/lessons.json`（规则）；
- `replies=N`：其他人的回复 → `work/replies-new.json`（逐条读、判断是否改变结论；如改变，重审：`collect-prs --numbers <pr>` + 子代理 + `apply-review-update --pr <pr>`）；
- `refresh=N`：刷新检视请求 → `work/refresh.json`（本期 `collect.mjs` 会强制纳入「应请求检视」；超过 20 条上限也全部精读）；
- `rejected=N`：merged/closed/draft 的请求被拒绝（已回复/关闭）。

回复作者的写法：
```bash
node scripts/reply-feedback.mjs --issue <issue号> --note "<回应>" --comment
```
注意：
- **`--note` 里不要用反引号**（bash 会命令替换，曾把评论内容弄坏；用普通文本或 '...' 引号）。
- issue 匹配：`state/feedback.json` 的条目 id 可能是 `body-<n>`、评论 id、或只在 `url` 里含 issue 号；`merge-threads` 合并后 canonical issue 可能没有对应 entry。
  此时：先用**合并前/被合并的 issue 号**跑 `reply-feedback`（写 ack，不加 `--comment`），再把同一段回应 POST 到 canonical issue：
  ```bash
  node -e 'import("./scripts/lib.mjs").then(async m=>{const c=m.makeClient(m.readToken());await c.gh("/repos/zzzzwwjj/vllm-ascend-review/issues/<canonical>/comments",{method:"POST",body:{body:"..."}})})'
  ```
- 回复里带 JSON/中文没问题，但要**转义好引号**（必要时先写临时脚本，用 heredoc `cat > /tmp/reply.mjs`）。

高优检视（`?hl=1`）：
- 由 issue 的「提醒检视 / 刷新检视」产生（`state/highlights.json`）；「完成检视」= 浏览器写 `state/marks.json`（publish 前合并到线上）或 `sync-review-status`。
- 需要**整批重刷高优**时（用户可能单独要求）：`collect-prs.mjs --numbers <高优 PR 列表>` → 用 `work/rebuild/<n>.json` 拼 `work/deep-input.json` 并 `split-deep.mjs`（会清空 `work/deep`，但**不要** `rm work/reviews`）→ 子代理（含 logic，并参考旧 review）→ `validate-reviews.mjs` → 逐个 `apply-review-update.mjs --pr <n>` → `render` → `build-search-index` → `publish`。
- 注意：**`work/reviews/` 每期开头会被清空**；`rm -rf work/reviews` 只在新一期开始（旧结论已进 DB 后）做。做高优局部重刷时不要清。

批注 → 规则（lessons）：`state/lessons.json` 5 条（001–005）。`ingest-feedback` 已处理 notes；如用户要求把历史检视意见总结成规则，产物在 `out/temp/review-rules-*.md`（见 §11）。

---

## 7. 发布与线上核验

发布：
```bash
node scripts/publish.mjs            # 成功输出 committed <sha> 与 state updated
```
- 机制：读 `out/` 全部文件 → 与 `state/published.json` 比较 sha256 → 用 Git Data API 一次 commit（跳过未变文件）→ 更新 `state/published.json`。token 泄漏扫描（含 token 或 `ghp_...` 模式直接拒绝）。
- 只改 state 不动 out 是没用的；out 由 `render.mjs` 从 state 重建。**`build-search-index.mjs` 是 render 之外的手动步骤**（历史坑：漏了会搜索索引不更新）。

Pages 轮询（等新 commit built）：
```bash
node -e 'import("./scripts/lib.mjs").then(async m=>{const c=m.makeClient(m.readToken());for(let i=0;i<14;i++){const b=await c.gh("/repos/zzzzwwjj/vllm-ascend-review/pages/builds/latest",{allow404:true});console.log(i,b?.status,(b?.commit||"").slice(0,8));if(b&&b.status==="built"&&(b.commit||"").startsWith("<前8位>"))break;await new Promise(r=>setTimeout(r,12000));}})'
```
线上核验（curl/fetch 页面数据）：
- `https://zzzzwwjj.github.io/vllm-ascend-review/data/db/manifest.json` → `current` 是否为新期、`totals` 是否正确；
- `.../data/db/editions/<current>.json` → `members`/`verdicts`；
- `.../data/db/prs/detail/<千位>.json` → 抽查本期 review 的 `verdict`/`logic`；
- `.../data/db/search.json` → 条数 = `shards` 总数，且本期 PR 在最新期；
- `.../data/db/highlights.json` → 条数。
- Pages CDN 偶发拉不到某个 detail 分片（`failed <url>`）：改用 GitHub contents API 核对同一文件（`/repos/.../contents/data/db/prs/detail/<shard>.json?ref=main`），不要谎报失败。

---

## 8. 定时任务（在新环境重建）

### 8.1 本机（Windows）现状：已停用

本机用 **Windows 任务计划程序** 承载定时触发（VS Code Automations 的 Local Agent Host 不支持定时，cloud automation 要求私有仓库而站点仓库是 public）：

| 任务名 | 时间（Asia/Shanghai） | 状态（2026-12-26） |
|---|---|---|
| `vllm-ascend-review-weekday` | 周一至周五 08:00 / 13:00 / 18:00 | **Disabled** |
| `vllm-ascend-review-weekend` | 周六、周日 13:00 | **Disabled** |

- 入口脚本：`scheduler/run-review.ps1`（调用 `copilot.exe -p <prompt> --allow-all --no-ask-user --no-auto-update -C <root>`，日志写 `logs/run-<时间戳>.log`）。
- prompt：`scheduler/prompt.md`（按 RUNBOOK 步骤）。
- 模型：默认走本地 `dsv41` 端点（BYOK：`COPILOT_PROVIDER_BASE_URL=http://80.48.33.146:1999/v1`、`COPILOT_PROVIDER_TYPE=openai`、`COPILOT_MODEL=dsv41`、`NO_PROXY` 加该 IP、key 读 `.secrets/local_model_key`）；设 `REVIEW_MODEL=copilot` 可切回 Copilot 订阅模型。
- 重新启用（仅当确认要在这台机器继续跑时）：
  ```powershell
  Enable-ScheduledTask -TaskName 'vllm-ascend-review-weekday'
  Enable-ScheduledTask -TaskName 'vllm-ascend-review-weekend'
  ```
  或重新注册：`powershell -ExecutionPolicy Bypass -File scheduler\register-tasks.ps1`。
- 查看状态：`Get-ScheduledTask -TaskName 'vllm-ascend-review-*' | Get-ScheduledTaskInfo`。

### 8.2 迁到新环境后重建

在新环境用**同样的时间表 + prompt** 重建（rrule 或等价 cron/计划任务）：

| 项 | 工作日任务 | 周末任务 |
|---|---|---|
| 旧环境（DSH）schedule id | `schedule-50216b2a-9a4b-46b5-9d27-cf45ae474446` | `schedule-ecc37e68-d0db-4542-89a5-64e55a8bd5d1` |
| 标题 | 更新 vLLM-Ascend 待我检视看板 | 休息日更新 vLLM-Ascend 待我检视看板 |
| rrule | `DTSTART;TZID=Asia/Shanghai:20261123T080000`<br>`RRULE:FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR;BYHOUR=8,13,18;BYMINUTE=0` | `DTSTART;TZID=Asia/Shanghai:20261128T130000`<br>`RRULE:FREQ=WEEKLY;BYDAY=SA,SU;BYHOUR=13;BYMINUTE=0` |
| target | 当前会话（新环境用新会话） | 同左 |
| 状态 | 本机已停用；新环境重建后启用 | 同左 |

**prompt（两处相同，可原样复制；也可只写「按 RUNBOOK.md 执行一期」）**：

```
按 <项目根>/RUNBOOK.md 执行一期「vLLM-Ascend 待我检视」更新。服务账号 zzzzwwjj，目标仓库 vllm-project/vllm-ascend。

步骤：
1. cd <项目根>，清空并重建 work/reviews。
2. node scripts/fetch-agent-review.mjs（同步 upstream 检视知识库）。
3. node scripts/refresh-states.mjs（PR 状态 + mergeStateStatus）。
4. node scripts/sync-review-status.mjs（GitHub 检视同步为 marks；请求晚于检视则清标记；已完成请求回复并关闭）。
5. node scripts/refresh-edition-stats.mjs（重算各期状态统计与色点）。
6. node scripts/merge-threads.mjs（合并重复 issue）。
7. node scripts/ingest-feedback.mjs（处理评论线程；批注蒸馏规则；回复用 reply-feedback.mjs；提醒/刷新清标记；merged/closed/draft 请求拒绝）。
8. node scripts/collect.mjs（请求优先精读，可超 20 条，再用新增补足）。
9. node scripts/split-deep.mjs，每批 5 个派发子代理：只评审 zzzzwwjj 负责的文件；先读 work/agent-review/L1 与 kb.domains 的 L2 清单；owned 为空写 "mode":"light"；用 fetch-file.mjs 核对 head；写 work/reviews/<n>.json 并在 rules 里引用规则 ID。
10. node scripts/render.mjs && node scripts/build-search-index.mjs && node scripts/publish.mjs。
11. 汇报：新增 N / 请求 R / 精读 M（简单检视 L）/ 列表 K / 合并 D / 回复 X / 拒绝 Z / GitHub 已检视 G，站点 https://zzzzwwjj.github.io/vllm-ascend-review/ 。失败步骤与错误必须报告。

约束：不要 git clone / git push（本机到 github.com 不可达），读写走 REST API；绝不泄露 token。
```

注意：**不要在两个环境同时跑**（会各自维护 `state/` 与 `published.json`，互相覆盖 edition/PR 归属）。本机任务已停用，新环境启用前确认本机未重新启用。

---

## 9. 新环境迁移步骤（新 agent 的 checklist）

1. 准备新目录（本机为 `D:\workspace\vllm-ascend-review`，旧环境为 `/workspace/project/vllm-ascend-review`），按 §2 拷贝文件；`.secrets/gh_token` 单独安全放置（Linux `chmod 600`）。
2. `node -v` 确认 ≥ v20；确认能 `curl -sI https://api.github.com`（或在 node 里 fetch）；`config.json` 无需改动（除非要求换站点仓库）。
3. 只读冒烟：
   ```bash
   node scripts/fetch-agent-review.mjs      # 应输出 overlay applied 2 / synced 28
   node scripts/render.mjs                  # 应输出 totals / highlights / docs/agent-review snapshot / edition=
   node scripts/test-app.mjs                # 应输出 home-stats（与 manifest.totals 一致）
   ```
   （此时先别 publish，除非确认要更新线上。）
4. 按 §8 在建好的新会话里创建两个 rrule 任务（工作日 + 周末）。
5. 手动完整跑一期（§4），确认：
   - `state/state.json` 的 `last_run_at` 前进；新增 edition；`manifest.totals` 的 `prs`/`reviewed` 增加；
   - `publish.mjs` 输出新 commit；Pages built；线上 `manifest.current` 已是新期；
   - 首页统计数字正确、最新期卡片有「逻辑链」面板；`docs/REVIEW-RULES.md`、`docs/agent-review/` 可访问。
6. **暂停旧环境两个任务**（用户已授权；迁移完成后执行）。确认旧环境不再触发。
   - 本机（Windows）任务已于 2026-12-26 停用（`Disabled`）；新环境启用前确认本机未重新启用。
7. 首次运行后核对：`state/published.json` 与线上最新 commit 一致；没有重复 edition；没有重复 PR 跨期（render 会移出旧期，正常）。
8. 交接确认（可勾选）：
   - [ ] 新环境能读 `api.github.com` 并鉴权成功
   - [ ] 手动一期发布成功、Pages built、线上核验通过
   - [ ] 两个新 rrule 任务已创建
   - [ ] 旧环境任务已暂停（本机 Windows 任务已 Disabled）
   - [ ] `.secrets/gh_token` 未出现在 `out/`、日志、仓库
   - [ ] `docs/agent-review` 快照、`docs/HANDOVER.md` 已在仓库

---

## 10. 经验与坑（务必看）

- **不要 git clone / git push**：旧环境到 `github.com` 不可达；全部走 REST（`scripts/lib.mjs` 的 `makeClient(token).gh()`）。`fetch-file.mjs` 也走 REST。
- **token 泄漏是红线**：不写进 `out/`、报告、提交、日志；`publish.mjs` 有扫描 guard；每次发布前可以 `TOK=$(cat .secrets/gh_token); grep -rlF "$TOK" out/` 自查（应为空）；环境变量里也别 echo token。
- **瞬时网络错误是常态**：`ConnectTimeoutError`、`fetch failed`、`UND_ERR_CONNECT_TIMEOUT`、GitHub 限流。处理：确认无半成品 → 重试（必要时隔几秒，最多 3 次）；并在汇报里如实写明「首跑失败、重试成功」。
- **不要用反引号在 `--note` 里**（bash 命令替换会破坏评论内容；历史踩过）。长文本用临时脚本/heredoc 写文件再提交。
- **提示词截断**：长的子代理 prompt 在本环境多次被截断（缺字段/缺模板行）；发完消息后不要假设子代理看到了完整 schema——可在 prompt 末尾附简短模板，或发现异常后 `send_message` 补发完整 JSON 模板。
- **`work/agent-review/` 每期被清空**：本地补充规则必须放 `work/agent-review-local/`，靠 `fetch-agent-review.mjs` 覆盖；新增本地规则也放 overlay 并同步更新 `docs/REVIEW-RULES.md`（渲染时自动快照到 `out/docs/agent-review/` 发布）。
- **`render.mjs` 不生成 search.json**：必须手动 `build-search-index.mjs`。
- **`work/reviews/` 每期清空**：只在新一期开始做；高优/回复的局部重审不要清空它（否则当期其他 PR 的 review 丢失；但 `render` 只读当前 `work/queue.json` 的成员，旧 review 已在 DB）。
- **`work/deep/` 清空**：`split-deep.mjs` 会清空重建（`rm -rf work/deep`）；若做局部重审，别跑 `split-deep` 把正跑批次的输入清掉（先等子代理读完；用独立 `work/deep/<n>.json` 或 `collect-prs` + 手工拼 `deep-input` 后再分）。
- **`apply-review-update` vs 新一期**：回复/重审若改结论且 PR 属于旧期，用 `apply-review-update --pr <n>` 原地更新（会重算该期 verdicts + manifest）；不要不必要地换期。
- **CODEOWNERS 会变**：每期 `collect.mjs` 重新抓并打印 `sha=… rules=… mine=…`；责任田曾从 23 变 31。owned 匹配是 last-match（更具体规则覆盖目录规则），所以如 `device_op.py` 归 @QwertyJack 而非目录 owner；ci-gate 的待批列表可能把目录 owner 也列进去，别被迷惑。
- **`state.json` tracked 与 DB `prs` 的差**：是早期跟踪但未进任何期的记录（38 个左右）；主页「已收录」用 DB 的 `prs`（`manifest.totals.prs`）。
- **数据修改顺序**：state 改完后要 `render` 才进 out，`build-search-index` 后 `publish`；只 publish 不 render 不会带新数据。
- **首页统计**：`render.mjs` 会写 `manifest.totals`（prs/reviewed/deep/light/editions），主页从 `state.idx.totals` 读取；`test-app.mjs` 有断言。
- **日期/时区**：全部按 `Asia/Shanghai` 汇报；rrule 里用 `TZID=Asia/Shanghai`。
- **告警**：不要因为「CI success」就当测试跑过——本仓库多个 PR 的 `ci.state=success` 只是 DCO/main/PR create 通过、unit-test/ci-basic 被 skip；子代理要核对 check-runs 并用 `tests` 字段写清。
- **PR 关系是最高价值输出**：同一改动的重复/backport/堆叠（如 owned patch 字节相同、文件集包含、分支缺依赖）应在 questions 里点明并给合入顺序建议。
- **Windows 环境注意**：本机默认 PATH 没有 `node`，用 DSH 自带运行时 `D:\Program Files\DSH NEXT\resources\runtime\x64\primary-runtime\dependencies\node\bin\node.exe`（`run-review.ps1` 会自动补 PATH）；`curl.exe` 需加 `--ssl-no-revoke` 才能访问 HTTPS；访问本地模型端点需绕过代理（`--noproxy '*'` 或 `NO_PROXY`）。
- **中文乱码坑（2026-12-24 踩过）**：子代理用 PowerShell 脚本改写 `work/reviews/*.json` 时，中文被写成 `?`（编码问题），`validate-reviews.mjs` 只校验长度/字段，没拦住，导致 5 个 PR 结论乱码发布。修复：`collect-prs.mjs --numbers <n...>` 重抓 → 重写 review → `validate-reviews` → `apply-review-update --pr <n>` → `build-search-index` → `publish`。建议在 `validate-reviews.mjs` 加乱码检测（连续 `?` 或 `\uFFFD`）。
- **本地模型端点 key 变更**：2026-12-24 上午 08:00/13:00 两次因 `HTTP 401` 失败（端点 API key 变更）；新 key 放 `.secrets/local_model_key`，`run-review.ps1` 读取。若再遇 401，先核对 key 文件。

---

## 11. 已有衍生产物 / 历史工作（供新 agent 了解）

- **规则知识库**：上游 `vllm-project/vllm-ascend/.github/agent-review/`（每期同步）+ 本地 overlay（`L1/principles.md` 三步逻辑链、`L1/reviewer-rules.md` 28 条 `L1#rb-*`）。公开副本在 `docs/agent-review/`（每期渲染自动快照发布）。
- **检视意见 → 规则总结**：`out/temp/review-rules-2026-09-16_2026-12-16.md`（8 组 28 条 + 证据链接）、`out/temp/review-comments-*.md/json`（130 条有效意见）；来源 `work/review-history.json`。
- **主页统计**：2,032 收录 / 992 精读（deep 935 / light 57）/ 77 期次（2026-12-26 迁出时点）；由 `manifest.totals` 驱动。
- **高优检视**：`?hl=1`；`state/highlights.json` + `marks.json`。
- **运行时临时产物**：`work/rebuild/`（`collect-prs` 输出）、`work/review-history.json` 等可留可删。
- **本机定时任务脚本**：`scheduler/`（`prompt.md`、`run-review.ps1`、`register-tasks.ps1`）；日志在 `logs/`。

---

## 12. 关键链接

- 站点：https://zzzzwwjj.github.io/vllm-ascend-review/
- 仓库：https://github.com/zzzzwwjj/vllm-ascend-review
- 高优检视：https://zzzzwwjj.github.io/vllm-ascend-review/?hl=1
- 规则与口径：https://github.com/zzzzwwjj/vllm-ascend-review/blob/main/docs/RULES.md
- 检视规则总览：https://github.com/zzzzwwjj/vllm-ascend-review/blob/main/docs/REVIEW-RULES.md
- 知识库全文：https://github.com/zzzzwwjj/vllm-ascend-review/tree/main/docs/agent-review
- 运维手册（排障）：`docs/OPERATIONS.md`

---

## 附：交接完成后的第一条指令（可直接发给新 agent）

> 你在 `<项目根>`（本机为 `D:\workspace\vllm-ascend-review`，旧环境为 `/workspace/project/vllm-ascend-review`）接手「vLLM-Ascend 待我检视」看板的定时任务。先完整阅读 `docs/HANDOVER.md`，再读 `RUNBOOK.md`、`docs/RULES.md`、`docs/REVIEW-RULES.md`。按 HANDOVER §9 做迁移检查清单；确认只读冒烟通过后，按 §8 创建两个 rrule 任务（工作日 08/13/18、周末 13:00，Asia/Shanghai）。旧环境任务已暂停（本机 Windows 任务已 Disabled）。之后每次触发按 HANDOVER §4 执行并汇报；任何失败（含瞬时网络错误与重试）如实写明。
