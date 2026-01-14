# 1.2 Git 基本概念

> 🎯 学习目标：理解 Git 的核心概念——工作区、暂存区、版本库，以及文件的三种状态

---

## 📚 Git 的三个区域

Git 管理文件时有三个核心区域，理解这三个区域是掌握 Git 的关键：

```
┌─────────────────────────────────────────────────────────────┐
│                      你的项目文件夹                          │
├─────────────────┬───────────────────┬───────────────────────┤
│   工作区         │    暂存区          │     版本库            │
│  (Working       │   (Staging        │   (Repository)        │
│   Directory)    │    Area/Index)    │                       │
├─────────────────┼───────────────────┼───────────────────────┤
│ 你直接编辑的     │  准备提交的        │   已提交的历史        │
│ 文件             │  更改快照          │   版本记录            │
└─────────────────┴───────────────────┴───────────────────────┘
```

### 1. 工作区 (Working Directory)

**定义**：你能直接看到和编辑的目录，就是你的项目文件夹。

```
📁 my-project/          ← 这就是工作区
├── index.html
├── style.css
├── script.js
└── .git/               ← 这个不是工作区，是版本库
```

### 2. 暂存区 (Staging Area / Index)

**定义**：一个临时存储区域，保存你准备提交的更改。

**通俗理解**：
- 想象你在整理房间，暂存区就像一个"待扔箱子"
- 你把要扔的东西放进箱子（`git add`）
- 最后一起扔掉（`git commit`）

```bash
# 把文件添加到暂存区
git add index.html

# 查看暂存区状态
git status
```

### 3. 版本库 (Repository)

**定义**：`.git` 目录，存储所有的提交历史和元数据。

```
📁 .git/
├── HEAD              # 指向当前分支
├── config            # 仓库配置
├── objects/          # 所有数据对象
├── refs/             # 分支和标签引用
└── ...
```

---

## 🔄 三种文件状态

Git 中的文件可能处于三种状态：

```mermaid
graph LR
    A[已修改<br/>Modified] -->|git add| B[已暂存<br/>Staged]
    B -->|git commit| C[已提交<br/>Committed]
    C -->|编辑文件| A

    style A fill:#ffcdd2
    style B fill:#fff9c4
    style C fill:#c8e6c9
```

| 状态 | 英文 | 说明 |
|------|------|------|
| 已修改 | Modified | 文件被修改了，但还没有添加到暂存区 |
| 已暂存 | Staged | 文件已添加到暂存区，等待提交 |
| 已提交 | Committed | 文件已经安全地保存在版本库中 |

### 示例演示

```bash
# 1. 创建新文件 → 状态：未跟踪 (Untracked)
echo "Hello Git" > hello.txt
git status
# 显示：Untracked files: hello.txt

# 2. 添加到暂存区 → 状态：已暂存 (Staged)
git add hello.txt
git status
# 显示：Changes to be committed: new file: hello.txt

# 3. 提交到版本库 → 状态：已提交 (Committed)
git commit -m "Add hello.txt"
git status
# 显示：nothing to commit, working tree clean

# 4. 修改文件 → 状态：已修改 (Modified)
echo "Hello World" >> hello.txt
git status
# 显示：Changes not staged for commit: modified: hello.txt
```

---

## 📊 Git 工作流程

标准的 Git 工作流程：

```
   工作区              暂存区              版本库
     │                  │                  │
     │   git add        │                  │
     ├─────────────────►│                  │
     │                  │   git commit     │
     │                  ├─────────────────►│
     │                  │                  │
     │◄─────────────────┼──────────────────┤
     │         git checkout / reset         │
     │                  │                  │
```

### 常用命令对应

| 操作 | 命令 | 说明 |
|------|------|------|
| 工作区 → 暂存区 | `git add <file>` | 添加更改到暂存区 |
| 暂存区 → 版本库 | `git commit` | 提交暂存的更改 |
| 版本库 → 工作区 | `git checkout <file>` | 恢复文件到上次提交状态 |

---

## 🗂️ Git 对象模型简介

Git 内部使用对象来存储数据，有四种基本对象：

```mermaid
graph TB
    subgraph "Git 对象类型"
        B["📄 Blob<br/>存储文件内容"]
        T["📁 Tree<br/>存储目录结构"]
        C["📝 Commit<br/>存储提交信息"]
        G["🏷️ Tag<br/>存储标签信息"]
    end
    
    C --> T
    T --> B
    T --> T
```

| 对象类型 | 作用 | 比喻 |
|----------|------|------|
| Blob | 存储文件内容 | 文件柜里的文件 |
| Tree | 存储目录结构 | 文件夹 |
| Commit | 存储提交快照 | 拍照留念 |
| Tag | 存储标签信息 | 书签 |

> 💡 **提示**：你暂时不需要深入了解对象模型，只需知道 Git 内部是通过这些对象来管理版本的。

---

## 🎯 形象比喻

把 Git 想象成一个**拍照系统**：

| Git 操作 | 拍照比喻 |
|----------|----------|
| 工作区 | 📸 你面前的场景（随时可以改变） |
| `git add` | 🖼️ 构图取景（选择要拍的内容） |
| 暂存区 | 📋 取景框里的画面（准备拍摄） |
| `git commit` | 📷 按下快门（永久保存） |
| 版本库 | 📚 相册（存储所有照片） |

---

## 📝 本章小结

| 概念 | 说明 |
|------|------|
| 工作区 | 你直接编辑的项目目录 |
| 暂存区 | 准备提交的更改的临时存储区 |
| 版本库 | .git 目录，存储所有历史版本 |
| 已修改 | 文件改变但未添加到暂存区 |
| 已暂存 | 文件已添加到暂存区，等待提交 |
| 已提交 | 文件已安全保存到版本库 |

---

## ➡️ 下一步

完成本章练习后，继续学习 [1.3 创建第一个仓库](../1.3-first-repo/README.md)

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
