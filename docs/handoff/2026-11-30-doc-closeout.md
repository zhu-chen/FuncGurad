# 文档收尾：清除写死的本机路径、统一超时口径

- 日期：2026-11-30
- 分支：`docs/path-and-timeout-cleanup`（从 `main` @ `922c28e` 拉出）
- 范围：只改文档，不改代码行为；未合并任何队友分支、未删分支、未加 CI、未重跑评测、未改 `hit_max_steps` 语义
- 关联：`README.md`、`docs/handoff/2026-11-24-p7-full-eval.md`、`docs/handoff/2026-11-23-p3-knowledge-rag.md`

## 1. 为什么做

仓库里有写死的本机绝对路径（含盘符），换机器后命令不可直接复制；README 与 P7 全量评测文档对
“单样本总超时”分别写 600 s 与 900 s，看起来矛盾。本分支只做这两类清理。

## 2. 改了什么

| 文件 | 处数 | 原文（本机盘符路径，已替换） | 新文 |
|---|---:|---|---|
| `README.md:137-138` | 1 | `# 本次全量运行使用 D 盘缓存…` + `--cache <盘符>\FuncGuardCache` | `# 本次全量运行把缓存放在仓库外的大容量目录…` + `--cache <仓库外缓存目录>` |
| `README.md:148` | 1 | 本次运行产物在 `<盘符>\FuncGuardCache\eval\`，仓库内副本… | 本次运行产物在所用缓存目录的 `eval/` 下，仓库内副本… |
| `README.md:162` | 1 | 完整产物在 `<盘符>\FuncGuardCache\eval\` | 完整产物在本次所用仓库外缓存目录的 `eval/` 下 |
| `2026-11-24-p7-full-eval.md:20` | 1 | 单样本总超时 900 s | 单样本总超时 900 s（`run_full_eval.py --timeout` 的默认值，会写入 `FUNCGUARD_AGENT_TIMEOUT`；`backend/config.py` 的代码默认是 600 s） |
| `2026-11-24-p7-full-eval.md:23` | 1 | 快照缓存 `<盘符>\FuncGuardCache`（C 盘空间不足，快照放 D 盘…） | 仓库外的大容量目录，由 `--cache` 指定（本轮因系统盘空间不足放在仓库外…） |
| `2026-11-24-p7-full-eval.md:92` | 1 | `--cache <盘符>\FuncGuardCache` | `--cache <仓库外缓存目录>` |
| `2026-11-24-p7-full-eval.md:100-103` | 4 | `<盘符>\FuncGuardCache\eval\...` 四行产物清单 | `<cache>/eval/...` |
| `2026-11-23-p3-knowledge-rag.md:39` | 1 | 带依赖的是 `<盘符>\anaconda\python.exe`（3.9.13） | 带依赖的是另一个 Python 3.9.13 解释器（安装位置因人而异） |

合计：3 个文件、10 处路径 + 1 处超时口径说明。

### 超时口径的依据

- `backend/config.py` 的 `FUNCGUARD_AGENT_TIMEOUT` 默认 `600`，这是代码默认值，README「真实模型配置」表写的 600 正确。
- `scripts/run_full_eval.py` 的 `--timeout` 默认 `900`，并在启动子进程前写入 `FUNCGUARD_AGENT_TIMEOUT`，
  所以全量评测实际是 900 s。两个数字都对，只是作用域不同。
- 处理方式：保留代码默认 600 不动，在 P7 全量评测文档里注明 900 来自驱动覆盖。没有改任何默认值。

## 3. 因与队友分支冲突而跳过（未改）

勘察时间点：2026-11-30。四个未合并分支的 head 如下，下列文件中与本次目标重叠的行一律未动。

| 分支 | HEAD | 最近提交 |
|---|---|---|
| `docs/task-4-repository-layout` | `c3b7d26` | 2026-11-30 15:16 |
| `fix/hit-max-steps` | `d387b02` | 2026-11-26 22:52 |
| `feat/p8-manual-input` | `1758c6c` | 2026-11-25 20:25 |
| `feat/retrieval-first-flow` | `3bb56fd` | 2026-11-26 22:57 |

### 3.1 `.agents/TODO.md`：未改（两条待办都跳过）

- 目标改动：把“300 条全量评测”的状态从“由队友进行中（未确认）”改为已完成；清掉“（这是哪位xd，麻烦写一下具体名字）”对话残留。
- 跳过原因：`feat/p8-manual-input` 直接删除第 0、1、3 节（含目标行 19、27-28、48），`docs/task-4-repository-layout`
  删除第 4 节（47-55 行），`fix/hit-max-steps` 与 `feat/retrieval-first-flow` 各自改第 3 节与第 7 节。目标行全部落在别人的改动区间内。
- 影响：在 `feat/p8-manual-input` 合入前，main 上这一条仍显示“进行中”，会误导读者。
- 合入后建议的替换文本（若 p8 不合入，请手动应用）：

```
## 1. 300 条全量评测

- 状态：已完成（2026-11-24）
- 结论：GLM-5.3-Flash 跑完 300 条 / 150 对，P-C 55 / P-V 67 / P-B 20 / P-R 8，等级 A；以队友提交的 result.jsonl（仓库根目录，300 行）
  与 docs/handoff/2026-11-24-p7-full-eval.md 为准。评分明细（summary.json、eval-report.json、status.jsonl）在 cache/ 与仓库外缓存目录，
  未入库，无法在仓库内独立复算配对指标；其中 106 条使用合成快照，真实快照子集为 94 对。
```

### 3.2 `.agents/PROGRESS.md:103`：未改

- 目标改动：该行仍写本机盘符缓存路径（`<盘符>\FuncGuardCache\eval\`）。
- 跳过原因：`feat/p8-manual-input` 的改动 hunk 从第 99 行开始，这一行是其上下文，改它会与 PR #13 冲突。

### 3.3 `docs/handoff/README.md` 索引行：未加

- 目标改动：为本文档新增一行索引。
- 跳过原因：`feat/p8-manual-input` 与 `feat/retrieval-first-flow` 都在第 10 行后插入新的第 11 行，同一个插入点。
- 合入后请补：

```
| 11/12 | [文档收尾：路径与超时口径](2026-11-30-doc-closeout.md) | 2026-11-30 | 清除写死的本机盘符路径、统一超时口径 | 已清 10 处路径；TODO 与 PROGRESS 各 1 处因与其他分支冲突暂留 |
```

### 3.4 `README.md:72`（超时行）：未改

- 该行是 `feat/retrieval-first-flow` 插入“Agent 提示词”行的上下文，改它会冲突；且该行本身写的就是代码默认值 600，不需要改。
  口径说明已放到 P7 全量评测文档。

## 4. 没做什么

- 未修改 `hit_max_steps` 语义（`fix/hit-max-steps` 由 WillLin 负责）。
- 未合并、未删除任何分支；未加 CI；未重跑评测；未改任何 `.py`。
- 未处理 `docs/handoff/2026-11-22-p4-agent-e2e.md` 里“默认 8 步 / 120 s”的历史口径：那是当时的记录，
  当前代码默认是 10 步 / 600 s，按交接索引的约定，历史文档保持原样。

## 5. 验证

```powershell
git diff --check
```

再全仓检索 `[A-Za-z]:\` 形式的盘符路径，确认只剩 `.agents/PROGRESS.md:103` 一处（见 3.2）。

## 6. 后续该谁做

| 事项 | 建议负责人 | 备注 |
|---|---|---|
| 合入 `feat/p8-manual-input` 后确认 TODO 第 0/1/3 节已删除、PROGRESS 第 103 行已随分支更新 | 认领人 `lukezhen` / cham_k | 若 p8 不合入，按 3.1 的文本手动改 TODO |
| 在合入本分支后补 `docs/handoff/README.md` 索引行 | 下一位合并者 | 文本见 3.3 |
| `docs/task-4-repository-layout` 与 README 目录说明的合并顺序 | WillLin（吴墨林） | 与本分支改的 README 行不重叠 |
| `hit_max_steps` 语义定稿（“步数耗尽”还是“进入最后一步”） | WillLin | 影响报告与前端展示口径 |
| 决定是否用新提示词重跑 300 条 | 项目负责人 | 提示词顺序改动后，现有成绩与 HEAD 代码不再对应 |