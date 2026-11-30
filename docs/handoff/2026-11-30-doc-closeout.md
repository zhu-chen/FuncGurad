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
- 合入后请补：行原文与编号顺延规则见 6.5。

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

再全仓检索 `[A-Za-z]:\` 形式的盘符路径：正文文件均已清理，仅 `.agents/PROGRESS.md:103` 一处
待 p8 合入后处理（见 3.2）。本文档 6.2 引用旧写法时一律用 `<盘符>` 占位，不再抄写真实路径。

## 6. 需要队友后续完成（可直接照做）

本节按“做什么 / 为什么 / 改哪里 / 合并时注意”写成清单。行号均指 `main` @ `922c28e` 的状态，
合并其他分支后行号会位移，请以原文内容定位。

### 6.1 把 TODO 里“300 条全量评测”改为已完成（p8 合入后）

- **做什么**：把 `.agents/TODO.md` 第 1 节的“状态”与“认领人”两行，换成已完成结论。
- **为什么**：该条目前仍写“由队友进行中（未确认）”，而评测已于 2026-11-24 跑完并入库，
  继续保留会误导新成员重复开跑。
- **改哪里**：`.agents/TODO.md` 第 1 节（`main` 上第 21–28 行）。p8 合入后该节会被从待办区移除，
  届时只需确认“已完成”区里有等价记录；若 p8 未合入，把第 27–28 行替换为：

```
- 状态：已完成（2026-11-24）
- 结论：GLM-5.3-Flash 跑完 300 条 / 150 对，P-C 55 / P-V 67 / P-B 20 / P-R 8，等级 A；以队友提交的
  result.jsonl（仓库根目录，300 行，仅 idx 与 prediction）和 docs/handoff/2026-11-24-p7-full-eval.md 为准。
  其中 106 条使用合成函数文本快照（真实快照 194 条，真实子集 94 对为 P-C 36 / P-V 41 / P-B 13 / P-R 4）。
  评分明细（summary.json、eval-report.json、status.jsonl）在 cache/ 与仓库外缓存目录，未入库，
  无法在仓库内独立复算配对指标。
- 认领人：<填中文姓名>
```

- **合并时注意**：`feat/p8-manual-input` 删除的正是第 0/1/3 节，`docs/task-4-repository-layout`
  删除第 4 节，两条分支与本节修改必然冲突。冲突时以“p8 的删除 + 在已完成区保留结论”为准，
  不要恢复“进行中”字样。

### 6.2 清掉 TODO 的对话残留与 PROGRESS 最后一处盘符路径（p8 合入后）

- **做什么**：确认 `.agents/TODO.md` 不再有“（这是哪位xd，麻烦写一下具体名字）”；把
  `.agents/PROGRESS.md` 第 103 行的盘符路径改成相对表述。
- **为什么**：前者是聊天残留，公开仓库里会显得不专业；后者是仓库内最后一处本机绝对路径，
  换机器后无法照抄。
- **改哪里**：
  - `.agents/TODO.md` 第 19、28、48 行（分别属于第 0、1、3 节）。p8 合入后这三节整体消失，
    通常无需再改；**若 p8 不合入**，逐行删掉括号内容，认领人写实际姓名。
  - `.agents/PROGRESS.md` 第 103 行，旧写法（本机盘符路径，此处用占位符代替）：

```
- 结果副本在 `cache/runs/full-eval/`（不入库），完整产物在 `<盘符>\FuncGuardCache\eval\`。
```

  改为：

```
- 结果副本在 `cache/runs/full-eval/`（不入库），完整产物在本次所用仓库外缓存目录的 `eval/` 下。
```

- **合并时注意**：该行是 p8 改动 hunk 的上下文行（p8 从第 99 行开始改），本分支因此没有动它。
  p8 合入后这一行仍在，需要单独补一次；两条分支同时改会冲突，先合 p8 再改这一行最省事。

### 6.3 四个未合并分支的合并顺序建议

| 顺序 | 分支 | 理由 | 合并注意 |
|---:|---|---|---|
| 1 | 本分支 `docs/path-and-timeout-cleanup` | 纯文档、无代码行为变化，先落地可让后续 PR 都基于干净的 README | 只与 `README.md` 评测段、`docs/handoff/` 两处文档相交 |
| 2 | `docs/task-4-repository-layout` | 纯文档，重写 README「目录说明」并关闭任务 4 | 与第 1 步不重叠；会删除 TODO 第 4 节，之后合 p8 时一起解 TODO 冲突 |
| 3 | `fix/hit-max-steps` | 代码量最小，只动 `loop.py` 一处赋值与对应测试 | 合并前先定 6.4 的语义问题；它会把 `tests/README.md` 的 xfail 说明改为常规用例 |
| 4 | `feat/p8-manual-input`（PR #13） | 改动面最大（新增 `adhoc_service.py`、2 个接口、前端与 18+4 条测试），放后面可只解一次文档冲突 | 与前三步在 `.agents/TODO.md`、`PROGRESS.md`、`README.md`、`docs/handoff/README.md`、`tests/README.md` 均相交；以 p8 的 TODO 重排为准 |
| 5 | `feat/retrieval-first-flow` | 它的父提交就是 `d387b02`（即第 3 步），第 3 步合入后它的 diff 只剩提示词与流程记录 | 合并后 HEAD 代码与已提交的 300 条成绩不再对应，须先按 6.4 拍板是否重跑 |

不推荐把 `feat/retrieval-first-flow` 直接合入而跳过第 3 步：那样 `hit_max_steps` 与提示词改动
会以一次提交进入 main，出问题时分不清是哪一项导致的成绩变化。

### 6.4 需要人拍板的两件事

1. **`hit_max_steps` 的语义**
   - 现状：main 上该字段恒为 False（赋值分支不可达）；`fix/hit-max-steps` 改为
     `0 < steps == settings.max_steps`，即“进入了最后一步强制收束”。
   - 影响：模型在最后一步正常收尾时该值也为 True（`tests/test_agent_loop.py` 已按此断言），
     字段名与含义不再一致；`report.json` 与前端若按“步数耗尽”展示会误读。
   - 需要定：保留字段名并改文档定义，还是改名（例如 `final_step_forced`）并同步报告、契约与前端。
     这一条由 WillLin 与报告使用方一起确认。

2. **改用 retrieval-first 提示词后是否重跑 300 条**
   - 现状：已入库的 300 条成绩对应旧提示词；`feat/retrieval-first-flow` 改了默认提示词顺序。
   - 选项：A. 评测复现时固定 `FUNCGUARD_AGENT_PROMPT_PROFILE=legacy`，成绩继续有效，但默认行为
     与成绩来源不一致；B. 用新提示词重跑 300 条并更新 README 与 P7 文档，成本约一轮全量评测。
   - 需要定：由项目负责人选择，并在 README「当前进度」里写明成绩对应的提示词配置。

### 6.5 交接索引要补的一行

- **做什么**：把本文档登记到 `docs/handoff/README.md` 的索引表。
- **为什么**：交接索引是新人入口，未登记的文档等于不可发现。
- **改哪里**：`docs/handoff/README.md` 索引表末行之后。原文如下（顺序号按当时实际排列顺延）：

```
| 11 | [文档收尾：路径与超时口径](2026-11-30-doc-closeout.md) | 2026-11-30 | 清除写死的本机盘符路径、统一超时口径 | 已清 10 处路径；TODO 与 PROGRESS 各 1 处因与其他分支冲突暂留 |
```

- **合并时注意**：`feat/p8-manual-input` 与 `feat/retrieval-first-flow` 都在第 10 行后插入新的第 11 行。
  若二者先合入，本行顺延为第 12 或第 13 行，只需改行首编号，正文不变。