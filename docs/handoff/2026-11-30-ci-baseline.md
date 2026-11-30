# CI 基线：GitHub Actions 跑 pytest 与空白检查

- 日期：2026-11-30
- 分支：`ci/pytest-baseline`（从 `main` @ `01a50ad` 拉出）
- 范围：新增 `.github/workflows/ci.yml`；修正 `docs/handoff/2026-11-30-doc-closeout.md` 的路径口径矛盾。
  未改任何代码逻辑、未改 `README.md` / `.agents/TODO.md` / `.agents/PROGRESS.md`、未合并任何分支。

## 1. CI 跑什么

工作流：`.github/workflows/ci.yml`，名称 `ci`。

| 项 | 值 |
|---|---|
| 触发 | `push`（所有分支）、`pull_request` |
| 运行环境 | `ubuntu-22.04`，`timeout-minutes: 10` |
| Python | 3.9（`actions/setup-python@v5`，`cache: pip`） |
| 依赖 | `requirements.txt` + `requirements-dev.txt` |
| 步骤 1 | 安装依赖（先升级 pip） |
| 步骤 2 | `python -m pytest -q` |
| 步骤 3 | `git diff --check origin/main...HEAD` 查行尾空白 |

说明：

- `checkout` 使用 `fetch-depth: 0`，因为空白检查要用 `origin/main` 做 merge-base。
- 空白检查只覆盖本分支相对 `main` 的改动。直接向 `main` 推送时范围为空，视为通过；这是有意为之，
  避免在主干上重扫全仓历史。
- `permissions: contents: read`，CI 不需要写权限。
- 固定 `ubuntu-22.04` 而非 `ubuntu-latest`：`ubuntu-latest` 已解析到 Ubuntu 26.04，
  `actions/setup-python` 没有该镜像的 Python 3.9 预编译版本，首次运行在“Set up Python 3.9”
  这一步直接失败（报错原文：`The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.`）。
  固定 22.04 后同一份工作流全绿。

## 2. 没覆盖什么

- **真实数据**：`dataset/`、`cache/`、快照、知识索引都不在仓库，`test_real_dataset_shape` 在 CI 里恒为 skip。
- **真实模型**：没有 key，也没有网络调用；provider 相关用例走 stub 或 fake。
- **前端**：不跑 `npm ci` / `npm run build`，`web/dist` 是否与 `web/src` 同步无法被 CI 发现。
- **脚本与 CLI 端到端**：`scripts/` 全量评测驱动、`backend.cli check` 的真实数据分支未执行。
- **SSE / 后台任务时序**：API 只测了错误路径与静态结构，没有起线程跑完一次 run。
- **代码质量**：没有 lint、format、类型检查，也没有覆盖率门槛；测试通过不等于风格一致。
- **Windows 专有行为**：CI 在 Linux 上跑，Windows 下的符号链接权限、盘符路径、`os.symlink` 差异不会被覆盖。
- **平台差异的已知点**：`repo_tools/base.py` 的 `resolve()` 会把 `\` 归一化为 `/`，
  所以 `..\secret.txt` 越界用例在 Linux 上同样生效；写文件均显式 `encoding="utf-8"`，
  不受系统默认编码影响。

## 3. 本地复现同一套命令

```powershell
python -m venv .venv-ci
.\.venv-ci\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m pytest -q
git diff --check origin/main...HEAD
```

Linux / macOS 把激活命令换成 `source .venv-ci/bin/activate`，其余相同。

**本机实测的一个坑**：这台机器的环境变量 `PYTHONPATH` 指向了另一个 Python 的
`site-packages`，会让新建 venv 看到全局包，从而“看起来装好了其实没装”。复现 CI 时先清掉：

```powershell
$env:PYTHONPATH = ""
```

CI 的 runner 默认没有 `PYTHONPATH`，因此不受影响；这一条只影响本地复现。

## 4. 失败时先看哪里

| 症状 | 先查 |
|---|---|
| `pip install` 阶段失败 | 依赖版本是否被新发布的包破坏；先看是 `requirements.txt` 还是 `requirements-dev.txt` 报的 |
| `ModuleNotFoundError: backend` / `rag` / `repo_tools` | 工作目录不对。测试依赖根目录在 `sys.path`，由 `tests/conftest.py` 保证；确认在仓库根执行 |
| 通过数从 90 变多或变少 | 是否有分支新增/删除用例；`pytest.ini` 的 `testpaths = tests` 是否被改 |
| skip 数量增加 | 用例用真实数据时才会 skip；CI 上应恒为 1 个 skip |
| `git diff --check` 失败 | 报出的文件:行 有行尾空格或制表符，直接在本地删掉再推 |
| 只有某个分支红、main 绿 | 先在该分支本地跑第 3 节的命令；对比 `main` 上同样命令的结果 |

## 5. 本次文档修复的前后对照

文件：`docs/handoff/2026-11-30-doc-closeout.md`。

| 位置 | 修改前 | 修改后 |
|---|---|---|
| 第 5 节验证 | “全仓检索 `[A-Za-z]:\` 形式的盘符路径，确认只剩 `.agents/PROGRESS.md:103` 一处” | “正文文件均已清理，仅 `.agents/PROGRESS.md:103` 一处待 p8 合入后处理；本文档 6.2 引用旧写法时一律用 `<盘符>` 占位” |
| 6.2 引用块 | 逐字抄写了带盘符的真实路径，导致文档自身又出现一处盘符 | 用 `<盘符>\FuncGuardCache\eval\` 占位，语义不变但不再泄露本机路径 |

原因：上一轮为写“原句→新句”对照而抄了原文，使第 5 节的“只剩一处”自相矛盾。
现在全仓 `[A-Za-z]:\` 检索的结果与第 5 节描述一致。

## 6. 本地复验记录

在仓库外新建干净 venv（`python -m venv`，Python 3.9.13），清空 `PYTHONPATH`，
按第 3 节的命令安装并运行：

```
90 passed, 1 skipped, 1 xfailed in 4.96s
```

关键包版本：`fastapi 0.128.8`、`uvicorn 0.39.0`、`httpx 0.28.1`、`jsonschema 4.25.1`、`pytest 8.4.2`。
与仓库既有的 90 passed / 1 skipped / 1 xfailed 基线一致。

## 7. 已知风险与后续

- CI 在 `ubuntu-22.04` 上跑，本地复验在 Windows 3.9.13 上跑。逐项核过平台相关用例（见第 2 节末），
  但首次运行仍是这台机器之外的第一次执行；若变红，按第 4 节定位，不要靠删除用例变绿。
- 未在 README 加 CI 徽章，也未把本文件登记进 `docs/handoff/README.md`：这两处正被
  `feat/p8-manual-input`、`feat/retrieval-first-flow`、`docs/task-4-repository-layout` 修改，
  按本轮约束不碰。索引行建议与 `2026-11-30-doc-closeout.md` 一起补，文本见该文档 6.5。
- 后续可加：`npm run build` 校验前端产物、`python -m backend.cli check` 的离线分支、覆盖率报告。