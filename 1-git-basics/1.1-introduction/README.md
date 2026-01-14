# 1.1 Git 简介与安装

> 🎯 学习目标：了解 Git 是什么，为什么需要版本控制，以及如何安装配置 Git

---

## 📚 什么是 Git？

**Git** 是一个分布式版本控制系统（Distributed Version Control System, DVCS），由 Linux 之父 Linus Torvalds 于 2005 年创建。

### 通俗理解

想象你正在写一本书：
- 📝 **没有 Git**：每次修改都需要手动备份，文件夹里堆满了 `论文_v1.doc`、`论文_v2.doc`、`论文_最终版.doc`、`论文_最终版_真的最终.doc`...
- ✨ **有了 Git**：自动记录每次修改，随时可以回到任意版本，还能看到每次改了什么

```
传统方式：
📁 项目文件夹/
├── 代码_v1.py
├── 代码_v2.py
├── 代码_修改版.py
├── 代码_最终版.py
└── 代码_最终版_李四修改.py  😱

使用 Git：
📁 项目文件夹/
├── 代码.py
└── .git/  ← Git 自动管理所有历史版本 ✨
```

---

## 🤔 为什么需要版本控制？

### 核心痛点与解决方案

| 痛点 | Git 解决方案 |
|------|-------------|
| 😰 改错代码想恢复 | 随时回退到任意历史版本 |
| 😵 多人同时修改冲突 | 智能合并，冲突提示 |
| 🤷 不知道谁改了什么 | 完整的修改历史记录 |
| 💾 担心电脑坏了丢代码 | 分布式存储，多处备份 |
| 🧪 想尝试新功能怕搞坏 | 分支功能，隔离开发 |

---

## 📊 Git vs 其他版本控制系统

```mermaid
graph TD
    subgraph "集中式 (SVN)"
        C[中央服务器] --> C1[开发者1]
        C --> C2[开发者2]
        C --> C3[开发者3]
    end
    
    subgraph "分布式 (Git)"
        G1[开发者1<br/>完整仓库] <--> G2[开发者2<br/>完整仓库]
        G2 <--> G3[开发者3<br/>完整仓库]
        G1 <--> G3
        G1 <--> R[远程仓库]
        G2 <--> R
        G3 <--> R
    end
```

| 特性 | Git (分布式) | SVN (集中式) |
|------|-------------|--------------|
| 离线工作 | ✅ 完全支持 | ❌ 需要联网 |
| 速度 | 🚀 本地操作，极快 | 🐢 依赖网络 |
| 分支 | 💡 轻量，秒级创建 | 🏋️ 重量级操作 |
| 数据安全 | 🔒 每人都有完整备份 | ⚠️ 服务器单点故障 |

---

## 💻 安装 Git

### Windows 安装

1. 访问 [Git 官网](https://git-scm.com/download/win)
2. 下载 Windows 安装包
3. 运行安装程序，使用默认选项即可

```powershell
# 安装完成后，打开 PowerShell 或 Git Bash 验证
git --version
# 输出示例：git version 2.43.0.windows.1
```

### macOS 安装

```bash
# 方法1：使用 Homebrew（推荐）
brew install git

# 方法2：安装 Xcode Command Line Tools
xcode-select --install
```

### Linux 安装

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install git

# CentOS/RHEL
sudo yum install git

# Fedora
sudo dnf install git
```

---

## ⚙️ 初始配置

安装完成后，需要配置用户信息（这些信息会记录在每次提交中）：

```bash
# 设置用户名（必须）
git config --global user.name "你的名字"

# 设置邮箱（必须）
git config --global user.email "your.email@example.com"

# 查看配置
git config --list

# 查看特定配置
git config user.name
git config user.email
```

### 配置级别

```mermaid
graph TB
    A["🖥️ system<br/>系统级（所有用户）"] --> B["👤 global<br/>用户级（当前用户）"]
    B --> C["📁 local<br/>仓库级（当前项目）"]
    
    style A fill:#e1f5fe
    style B fill:#fff3e0
    style C fill:#e8f5e9
```

| 级别 | 命令参数 | 配置文件位置 | 作用范围 |
|------|---------|--------------|----------|
| system | `--system` | `/etc/gitconfig` | 所有用户 |
| global | `--global` | `~/.gitconfig` | 当前用户 |
| local | `--local` | `.git/config` | 当前仓库 |

> ⚠️ **优先级**：local > global > system（局部配置覆盖全局配置）

---

## 🔧 推荐配置

```bash
# 设置默认编辑器为 VS Code
git config --global core.editor "code --wait"

# 设置默认分支名为 main
git config --global init.defaultBranch main

# 启用颜色输出
git config --global color.ui auto

# 配置换行符处理（Windows 用户推荐）
git config --global core.autocrlf true

# 配置换行符处理（Mac/Linux 用户推荐）
git config --global core.autocrlf input
```

---

## ✅ 验证安装

```bash
# 检查版本
git --version

# 检查配置
git config --list

# 获取帮助
git help
git help config
```

---

## 📝 本章小结

| 概念 | 说明 |
|------|------|
| Git | 分布式版本控制系统，记录文件的修改历史 |
| 分布式 | 每个开发者都有完整的仓库副本 |
| 版本控制 | 追踪和管理文件变化的系统 |
| 配置级别 | system（系统）< global（用户）< local（仓库）|

---

## ➡️ 下一步

完成本章练习后，继续学习 [1.2 Git 基本概念](../1.2-concepts/README.md)

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
