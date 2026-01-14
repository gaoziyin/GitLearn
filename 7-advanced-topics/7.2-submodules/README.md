# 7.2 Git 子模块

> 🎯 学习目标：使用 `git submodule` 管理子项目

---

## 📚 什么是子模块？

在一个 Git 仓库中嵌入另一个 Git 仓库。

---

## 🔧 基本命令

```bash
# 添加子模块
git submodule add <url> <path>

# 克隆含子模块的仓库
git clone --recurse-submodules <url>

# 初始化子模块
git submodule init
git submodule update

# 更新子模块
git submodule update --remote
```

---

## 🎯 使用场景

- 共享公共库
- 管理第三方依赖
- 分离大型项目

---

## ⚖️ Submodule vs Subtree

| 特性 | Submodule | Subtree |
|------|-----------|---------|
| 独立历史 | 是 | 合并 |
| 复杂度 | 较高 | 较低 |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
