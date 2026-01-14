# 4.2 GitHub/GitLab 使用

> 🎯 学习目标：学会在 GitHub/GitLab 创建仓库，配置 SSH 密钥

---

## 📋 创建远程仓库

### GitHub
1. 登录 github.com
2. 点击 "New repository"
3. 填写仓库名称
4. 选择公开/私有
5. 点击 "Create repository"

### GitLab
1. 登录 gitlab.com
2. 点击 "New project"
3. 选择 "Create blank project"
4. 填写项目信息
5. 点击 "Create project"

---

## 🔐 配置 SSH 密钥

### 1. 生成密钥

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

### 2. 添加到 ssh-agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

### 3. 复制公钥

```bash
# Windows
cat ~/.ssh/id_ed25519.pub | clip

# Mac
cat ~/.ssh/id_ed25519.pub | pbcopy

# Linux
cat ~/.ssh/id_ed25519.pub
```

### 4. 添加到 GitHub/GitLab

- GitHub: Settings → SSH and GPG keys → New SSH key
- GitLab: Preferences → SSH Keys

### 5. 测试连接

```bash
ssh -T git@github.com
ssh -T git@gitlab.com
```

---

## 📝 本章小结

| 步骤 | 操作 |
|------|------|
| 生成密钥 | `ssh-keygen -t ed25519` |
| 复制公钥 | `cat ~/.ssh/id_ed25519.pub` |
| 测试连接 | `ssh -T git@github.com` |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
