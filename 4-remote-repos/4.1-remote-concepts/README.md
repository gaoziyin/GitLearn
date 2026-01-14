# 4.1 远程仓库概念

> 🎯 学习目标：理解远程仓库，掌握 `git remote` 管理远程连接

---

## 📚 什么是远程仓库？

远程仓库是托管在网络上的项目副本（如 GitHub、GitLab），用于：
- 👥 团队协作
- 💾 代码备份
- 🌐 代码共享

---

## 🔍 查看远程仓库

```bash
# 查看远程仓库列表
git remote

# 查看详细信息（URL）
git remote -v

# 查看特定远程仓库信息
git remote show origin
```

---

## ➕ 添加远程仓库

```bash
git remote add <name> <url>

# 示例
git remote add origin https://github.com/user/repo.git
```

---

## 🔧 管理远程仓库

```bash
# 重命名
git remote rename origin upstream

# 删除
git remote remove origin

# 修改 URL
git remote set-url origin <new-url>
```

---

## 🔐 HTTPS vs SSH

| 协议 | URL 格式 | 特点 |
|------|----------|------|
| HTTPS | `https://github.com/...` | 简单，需输入密码 |
| SSH | `git@github.com:...` | 需配置密钥，免密 |

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git remote` | 查看远程仓库 |
| `git remote -v` | 查看远程仓库 URL |
| `git remote add` | 添加远程仓库 |
| `git remote remove` | 删除远程仓库 |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
