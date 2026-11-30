# 仓库结构说明（2026-11-30）

## 范围

- 修订 [README「目录说明」](../../README.md#目录说明)，覆盖 Git 跟踪的 14 个顶层目录和 9 个根文件，并区分课程题目与课件、本地课程数据、缓存与已入库产物。
- 澄清四个 Agent 工具的实现、schema、注册与分发位于 `repo_tools/`。完整清单不在本页重复，统一以 README 为准。

## 复核命令

```bash
git status --short --branch
git rev-parse HEAD
git ls-tree --name-only HEAD
git diff --check
git show HEAD:README.md
```
