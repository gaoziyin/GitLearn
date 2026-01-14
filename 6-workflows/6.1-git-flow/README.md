# 6.1 Git Flow

> 🎯 学习目标：理解 Git Flow 工作流模型

---

## 📚 Git Flow 分支模型

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "dev1"
    branch feature/login
    checkout feature/login
    commit id: "login1"
    commit id: "login2"
    checkout develop
    merge feature/login
    branch release/1.0
    checkout release/1.0
    commit id: "fix"
    checkout main
    merge release/1.0 tag: "v1.0"
    checkout develop
    merge release/1.0
```

---

## 🌿 分支类型

| 分支 | 用途 | 生命周期 |
|------|------|----------|
| `main` | 生产代码 | 永久 |
| `develop` | 开发主线 | 永久 |
| `feature/*` | 新功能 | 临时 |
| `release/*` | 发布准备 | 临时 |
| `hotfix/*` | 紧急修复 | 临时 |

---

## 🔧 工作流程

1. 从 `develop` 创建 `feature` 分支
2. 开发完成后合并回 `develop`
3. 准备发布时创建 `release` 分支
4. 发布后合并到 `main` 并打标签
5. 紧急修复从 `main` 创建 `hotfix`

---

## 📝 本章小结

Git Flow 适合：
- 有计划发布周期的项目
- 需要维护多个版本的项目

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
