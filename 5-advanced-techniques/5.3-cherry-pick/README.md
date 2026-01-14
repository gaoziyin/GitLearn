# 5.3 Cherry-pick

> 🎯 学习目标：使用 `git cherry-pick` 选择性应用提交

---

## 📚 什么是 Cherry-pick？

从其他分支"摘取"特定的提交应用到当前分支。

---

## 🔧 基本用法

```bash
# 应用单个提交
git cherry-pick <commit-hash>

# 应用多个提交
git cherry-pick <hash1> <hash2>

# 不自动提交
git cherry-pick --no-commit <hash>
```

---

## 🎯 使用场景

1. 需要将某个 bug 修复应用到多个分支
2. 从废弃分支中恢复有用的提交
3. 选择性地迁移功能

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git cherry-pick <hash>` | 应用指定提交 |
| `--no-commit` | 不自动提交 |
| `--abort` | 取消操作 |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
