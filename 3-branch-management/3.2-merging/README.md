# 3.2 分支合并

> 🎯 学习目标：掌握 `git merge` 的使用，理解 Fast-forward 和三方合并

---

## 🔀 git merge 基础

```bash
# 将 feature 合并到当前分支
git merge <branch-name>
```

---

## 📊 两种合并方式

### Fast-forward 合并

当目标分支没有新提交时，直接移动指针：

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    checkout feature
    commit id: "F1"
    commit id: "F2"
```

```bash
git switch main
git merge feature  # Fast-forward
```

### 三方合并

当两个分支都有新提交时，创建合并提交：

```mermaid
gitGraph
    commit id: "C1"
    commit id: "C2"
    branch feature
    checkout feature
    commit id: "F1"
    checkout main
    commit id: "C3"
    merge feature id: "合并"
```

---

## 💡 合并选项

```bash
# 禁止 Fast-forward，总是创建合并提交
git merge --no-ff feature

# 合并但不提交
git merge --no-commit feature

# 压缩合并（将所有提交合并为一个）
git merge --squash feature
```

---

## 🎯 实战示例

```bash
# 1. 创建功能分支并开发
git switch -c feature/login
echo "login" > login.js
git add . && git commit -m "add login"

# 2. 切回主分支
git switch main

# 3. 合并功能分支
git merge feature/login

# 4. 删除已合并的分支
git branch -d feature/login
```

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git merge <branch>` | 合并分支 |
| `git merge --no-ff` | 禁止快进合并 |
| `git merge --squash` | 压缩合并 |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
