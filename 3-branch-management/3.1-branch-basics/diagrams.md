# 3.1 流程图：分支基础

---

## 📊 分支概念

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    checkout feature
    commit id: "F1"
    commit id: "F2"
    checkout main
    commit id: "C3"
```

---

## 🔀 分支操作流程

```mermaid
flowchart LR
    A["git branch feature"] --> B["git switch feature"]
    B --> C["开发 & 提交"]
    C --> D["git switch main"]
    D --> E["git merge feature"]
```

---

## 📋 分支命令速查

```mermaid
graph TD
    BRANCH["分支操作"]
    BRANCH --> VIEW["查看: git branch"]
    BRANCH --> CREATE["创建: git branch name"]
    BRANCH --> SWITCH["切换: git switch name"]
    BRANCH --> DELETE["删除: git branch -d name"]
```

---

> 📖 [返回教程](README.md) | [练习题](exercises.md)
