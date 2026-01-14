# 4.3 协作开发流程

> 🎯 学习目标：掌握 push、pull、fetch 操作，理解 Pull Request 流程

---

## 📤 git push - 推送

```bash
# 推送到远程
git push origin main

# 首次推送并设置上游
git push -u origin main

# 强制推送（慎用）
git push --force
```

---

## 📥 git pull - 拉取

```bash
# 拉取并合并
git pull origin main

# 等同于
git fetch origin
git merge origin/main
```

---

## 🔄 git fetch - 获取

```bash
# 获取远程更新（不合并）
git fetch origin

# 查看远程分支
git branch -r
```

### fetch vs pull

| 命令 | 作用 |
|------|------|
| `fetch` | 只下载，不合并 |
| `pull` | 下载并合并 |

---

## 🔀 Pull Request 流程

```mermaid
flowchart TD
    A["Fork 项目"] --> B["Clone 到本地"]
    B --> C["创建分支开发"]
    C --> D["Push 到自己的仓库"]
    D --> E["创建 Pull Request"]
    E --> F["Code Review"]
    F --> G["合并到主仓库"]
```

### 步骤

1. **Fork** - 复制项目到自己账户
2. **Clone** - 克隆到本地
3. **Branch** - 创建功能分支
4. **Commit** - 开发并提交
5. **Push** - 推送到自己的仓库
6. **PR** - 创建 Pull Request
7. **Review** - 代码审查
8. **Merge** - 合并到主项目

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git push` | 推送本地提交到远程 |
| `git pull` | 拉取远程更新并合并 |
| `git fetch` | 获取远程更新（不合并）|

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
