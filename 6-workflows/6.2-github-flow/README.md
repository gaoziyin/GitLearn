# 6.2 GitHub Flow

> 🎯 学习目标：理解简化的 GitHub Flow 工作流

---

## 📚 GitHub Flow 简介

比 Git Flow 更简单，只有一个长期分支 `main`。

```mermaid
gitGraph
    commit id: "c1"
    branch feature
    checkout feature
    commit id: "f1"
    commit id: "f2"
    checkout main
    merge feature id: "PR合并"
    commit id: "c2"
```

---

## 🔄 工作流程

1. 从 `main` 创建分支
2. 开发并频繁提交
3. 创建 Pull Request
4. 讨论和代码审查
5. 合并到 `main`
6. 立即部署

---

## ⚖️ Git Flow vs GitHub Flow

| 特性 | Git Flow | GitHub Flow |
|------|----------|-------------|
| 复杂度 | 较高 | 简单 |
| 分支数 | 多种类型 | 主要两种 |
| 适用 | 版本发布 | 持续部署 |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
