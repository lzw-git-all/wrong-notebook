# 本地分支工作流

本文件记录个人 fork 的分支维护方式，只保存在 `local/main` 分支，不进入上游 `main`。

## 分支与远程

| 名称 | 用途 |
| --- | --- |
| `origin` | 上游 `margrop/wrong-notebook` |
| `github` | 个人 fork `lzw-git-all/wrong-notebook` |
| `main` | 上游镜像，只做快进更新，不提交个人改动 |
| `local/main` | 个人主线，日常开发在这里集成，推送到 `github/local/main` |
| 功能分支 | 从 `local/main` 创建，合并后删除 |
| 上游 PR 分支 | 从干净的 `main` 创建，只包含准备提交到上游的改动 |

## 日常开发

1. 从个人主线创建功能分支。

```bash
git switch local/main
git pull --ff-only
git switch -c feat/my-feature
```

2. 开发、提交并运行 [AGENTS.md](../AGENTS.md) 要求的检查。
3. 合回 `local/main`，确认检查通过后删除功能分支。

```bash
git switch local/main
git merge --no-ff feat/my-feature
git branch -d feat/my-feature
```

## 同步上游 main

在个人主线上保留合并历史，不用 rebase 改写已经推送过的提交。

```bash
git fetch origin main:main
git switch local/main
git merge main
```

解决冲突后运行相关检查，再推送到 fork。

```bash
git push github local/main
```

## 向上游提交 PR

上游 PR 从干净的 `main` 创建，避免混入 `local/main` 中的本地功能。

```bash
git fetch origin main:main
git switch main
git switch -c fix/upstream-bug
```

开发并验证后推送到 fork，然后打开 PR。

```bash
git push github fix/upstream-bug
gh pr create --repo margrop/wrong-notebook --base main --head lzw-git-all:fix/upstream-bug
```

PR 合并后同步上游 `main` 到个人主线，再删除 PR 分支。

```bash
git fetch origin main:main
git switch local/main
git merge main
git push github local/main
git branch -D fix/upstream-bug
git push github --delete fix/upstream-bug
```

## 约束

- 不把 `local/main` 合并进 `main`，也不向 `origin` 推送本地分支。
- 不改写已经推送的 `local/main` 历史，不做 force push。
- 个人工作区的未提交改动先用 `git stash push --include-untracked -m "说明"` 保存，不要带到无关分支。
- 已合并的上游 PR 分支可以删除，PR 页面、提交记录和评审意见会保留。
