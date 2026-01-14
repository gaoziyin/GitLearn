# 3.1 分支基础

> 🎯 学习目标：理解分支概念，掌握创建、切换、删除分支的操作

---

## 📚 什么是分支？

分支就像是代码的平行宇宙，让你可以：
- 🧪 在不影响主线的情况下开发新功能
- 🐛 安全地修复 bug
- 👥 多人同时开发不同功能

```mermaid
gitGraph
    commit id: "初始"
    commit id: "功能A"
    branch feature
    checkout feature
    commit id: "新功能1"
    commit id: "新功能2"
    checkout main
    commit id: "主线开发"
    merge feature id: "合并"
```

---

## 🔍 查看分支

```bash
# 查看本地分支
git branch

# 查看所有分支（包括远程）
git branch -a

# 查看分支详情
git branch -v
```

---

## ➕ 创建分支

```bash
# 创建分支
git branch <branch-name>

# 创建并切换到新分支
git checkout -b <branch-name>
git switch -c <branch-name>  # 新语法
```

---

## 🔀 切换分支

```bash
# 切换分支
git checkout <branch-name>
git switch <branch-name>  # 新语法

# 切换到上一个分支
git checkout -
```

---

## ❌ 删除分支

```bash
# 删除已合并的分支
git branch -d <branch-name>

# 强制删除分支
git branch -D <branch-name>
```

---

## 🎯 实战示例

```bash
# 1. 创建功能分支
git switch -c feature/login

# 2. 在分支上开发
echo "login code" > login.js
git add .
git commit -m "feat: add login"

# 3. 切回主分支
git switch main

# 4. 查看分支
git branch -v
```

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git branch` | 查看分支 |
| `git branch <name>` | 创建分支 |
| `git switch <name>` | 切换分支 |
| `git switch -c <name>` | 创建并切换 |
| `git branch -d <name>` | 删除分支 |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
