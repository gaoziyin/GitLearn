# 4.1 练习题 + 流程图

---

## 📝 练习

### 练习 1：添加远程仓库

```bash
git init my-project && cd my-project
git remote add origin https://github.com/user/repo.git
git remote -v
```

### 练习 2：管理多个远程

添加一个名为 `upstream` 的远程仓库。

---

## 📊 流程图

```mermaid
graph TD
    LOCAL["本地仓库"] <-->|"push/pull"| REMOTE["远程仓库"]
    REMOTE --> GITHUB["GitHub"]
    REMOTE --> GITLAB["GitLab"]
```

---

> 📖 [返回教程](README.md)
