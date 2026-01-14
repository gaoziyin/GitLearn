# 5.1 Rebase 操作

> 🎯 学习目标：理解 Rebase 原理，掌握使用方法

---

## 📚 什么是 Rebase？

Rebase 将一个分支的提交"变基"到另一个分支上，创建更线性的历史。

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    checkout feature
    commit id: "F1"
    checkout main
    commit id: "C3"
```

执行 `git rebase main` 后：

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    commit id: "C3"
    commit id: "F1'"
```

---

## 🔧 基本用法

```bash
# 将当前分支变基到 main
git checkout feature
git rebase main

# 交互式 rebase
git rebase -i HEAD~3
```

---

## ⚖️ Rebase vs Merge

| 特性 | Rebase | Merge |
|------|--------|-------|
| 历史 | 线性 | 保留分支 |
| 提交 | 重写 | 保留原样 |
| 适用 | 本地整理 | 团队协作 |

---

## ⚠️ 黄金法则

**不要对已推送的提交进行 rebase！**

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git rebase main` | 变基到 main |
| `git rebase -i` | 交互式变基 |
| `git rebase --abort` | 取消变基 |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
