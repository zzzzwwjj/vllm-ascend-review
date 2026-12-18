# Reviewer Rules（来自 zzzzwwjj 近三个月检视意见的归纳）

来源：`vllm-ascend-review/temp/review-rules-2026-09-16_2026-12-16.md`（130 条有效检视意见，28 条规则）。
这些是**本地补充**规则，ID 用 `L1#rb-*`，与上游 `L1/checklist.md` 的 `L1#*` 一起引用。
优先级默认：`MUST-FIX` 会挡合入，`SHOULD-FIX` 要求修，`NIT` 是建议。

## 配置与开关

- `L1#rb-config-env` [MUST-FIX]: 不新增环境变量（`VLLM_ASCEND_*`）。用户可调开关走
  `vllm_ascend/ascend_config.py` 的 typed 配置；已有上游开关能表达就复用上游。
- `L1#rb-config-auto` [SHOULD-FIX]: 能自动推导就不要加外部参数。"加参数"是最后手段，先问能否自动判断。
- `L1#rb-config-docs` [SHOULD-FIX]: 新增用户可见配置必须同步 `additional_config.md`
  （键、默认、生效条件）与迁移说明；release note fragment 文件名 = PR 号。
- `L1#rb-config-validate` [SHOULD-FIX]: 外部参数要有配套校验：不适用的硬件/组合应在启动期报错或明确拒绝。

## 临时规避与 TODO

- `L1#rb-todo-workaround` [MUST-FIX]: 任何针对算子/上游限制的 workaround 必须在代码旁写 TODO：
  根因 + 规避方式 + 撤销条件（上游 PR / issue 号 / 版本）。
- `L1#rb-sunset` [SHOULD-FIX]: 临时代码要能"过期即删"：写清 sunset 条件、绑定上游 PR，
  并收敛到一处，不要散落成多处兼容分支。
- `L1#rb-upstream-first` [SHOULD-FIX]: 上游缺陷优先推动上游或算子 owner 解决
  （开 issue / 提 PR / 提需求），不要在框架侧长期分叉。

## 代码结构与可维护性

- `L1#rb-simplify` [SHOULD-FIX]: 条件判断过多就要简化，或者加注释说明每条为什么必要；"堆特判"不可维护。
- `L1#rb-file-placement` [SHOULD-FIX]: 代码放对文件：子流程不要塞进主流程文件
  （`worker.py` / `model_runner.py`），通用逻辑不要放错目录。
- `L1#rb-reuse-upstream` [SHOULD-FIX]: 不要重复（或重定义）上游已有的实现；能用上游类/函数就复用，不能就说明理由。
- `L1#rb-remove-dead` [SHOULD-FIX]: 无用的类/函数/变量/分支直接删，删干净。
- `L1#rb-no-model-branch` [SHOULD-FIX]: 模型特有的分支/类不要混进通用路径
  （如 MetadataBuilder 子类判断写进 `build_*`），要么抽象、要么加 TODO。

## 性能与优化

- `L1#rb-perf-measured` [SHOULD-FIX]: 优化必须给出可量化的收益（对比数据/场景），否则不要为它加特殊路径。
- `L1#rb-optimize-op` [SHOULD-FIX]: 该优化底层算子就优化底层算子，而不是绕开它
  （如优化 `torch.cat` / matmul，而不是用 gmm 跑 linear）。
- `L1#rb-upstream-pr` [SHOULD-FIX]: 通用性优化应提上游 PR，本地保留就加 TODO 说明何时删。

## 文档、注释与英文

- `L1#rb-english` [MUST-FIX]: 注释、文档、测试里一律英文（中文注释/中文文档是硬伤，必须改）。
- `L1#rb-doc-placement` [SHOULD-FIX]: 文档要放对位置并说清"为什么"：
  模型专属说明放该模型 tutorial，算子文档放 ops 目录。
- `L1#rb-comment-why` [SHOULD-FIX]: 绕过/兼容/特殊分支要加注释解释"为什么需要它"。

## 归属与协作

- `L1#rb-codeowners` [MUST-FIX]: 新文件必须进 `.github/CODEOWNERS`（按目录补对应 owner）。
- `L1#rb-owner-routing` [SHOULD-FIX]: 按模块分派 owner：attn backend 归模型 owner；
  v2 的 `input_batch`/`model_runner`/`model_states`/`block_table`/`states`/`utils` 指定负责人。
- `L1#rb-no-mrv1` [SHOULD-FIX]: 不要适配即将废弃的 MRV1（V1 会下线，别在 v1 路径上投入）。
- `L1#rb-model-dir` [SHOULD-FIX]: 模型专属的类/文件放 `models/<model>/`，不要放通用 ops 或使用通用类名。

## 正确性与健壮性

- `L1#rb-no-silent-none` [MUST-FIX]: 不要静默返回 None / 静默失败；要么给完整 fallback 实现，要么显式报错。
- `L1#rb-cross-hw` [SHOULD-FIX]: 改一个后端/芯片时，先检查其它后端、其它芯片是否同样有问题（310P / A3 / A5）。
- `L1#rb-no-risky-op` [MUST-FIX]: 有风险的操作不允许（例如在日志/配置里做可能出问题的操作）。
- `L1#rb-startup-validate` [SHOULD-FIX]: 该在启动期校验的就在启动期校验（如 model/platform 校验），别让错误在运行时才暴露。

## PR 规范

- `L1#rb-pr-title` [NIT]: PR 标题要带标签（`[Feature]` / `[BugFix]` / `[Performance]` / `[Misc]` 等）。
- `L1#rb-pr-scope` [SHOULD-FIX]: 一个 PR 只做一件事；夹带与主题无关的改动要拆出去。

## 与三步逻辑链的关系

`L1/principles.md` 的「目的 → 实现 → 架构」决定 **verdict**（该不该做、该不该这么实现）；
本文件决定 **risks / questions / rules**（实现细节是否达标）。
