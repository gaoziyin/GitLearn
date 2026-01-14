# 1.3 创建第一个仓库

> 🎯 学习目标：学会使用 `git init` 创建仓库、`git clone` 克隆仓库，理解 `.git` 目录结构

---

## 📚 两种获取仓库的方式

```mermaid
graph TD
    A[获取 Git 仓库] --> B{选择方式}
    B -->|本地创建| C["git init<br/>在现有目录创建"]
    B -->|远程克隆| D["git clone<br/>复制现有仓库"]
    
    style C fill:#e3f2fd
    style D fill:#e8f5e9
```

---

## 🆕 方式一：git init 创建新仓库

### 基本用法

```bash
# 在当前目录创建仓库
git init

# 在指定目录创建仓库
git init my-project
```

### 实际操作演示

```bash
# 1. 创建项目目录
mkdir my-first-repo
cd my-first-repo

# 2. 初始化 Git 仓库
git init

# 输出：Initialized empty Git repository in /path/to/my-first-repo/.git/
```

### 初始化后的目录结构

```
📁 my-first-repo/
└── 📁 .git/          ← Git 版本库（隐藏目录）
    ├── HEAD          ← 当前分支指针
    ├── config        ← 仓库配置
    ├── description   ← 仓库描述（GitWeb用）
    ├── hooks/        ← 钩子脚本
    ├── info/         ← 排除文件配置
    ├── objects/      ← 对象存储
    └── refs/         ← 引用（分支、标签）
```

---

## 📥 方式二：git clone 克隆仓库

### 基本用法

```bash
# 克隆远程仓库到当前目录
git clone <repository-url>

# 克隆到指定目录
git clone <repository-url> <directory-name>

# 克隆指定分支
git clone -b <branch-name> <repository-url>
```

### 示例

```bash
# 克隆 GitHub 仓库
git clone https://github.com/username/repo.git

# 克隆到自定义目录
git clone https://github.com/username/repo.git my-local-copy

# 使用 SSH 克隆（需要配置 SSH key）
git clone git@github.com:username/repo.git
```

### clone vs init 对比

| 特性 | git init | git clone |
|------|----------|-----------|
| 用途 | 创建新项目 | 复制现有项目 |
| 历史记录 | 空仓库 | 包含完整历史 |
| 远程连接 | 无 | 自动配置 origin |
| 适用场景 | 从零开始 | 参与已有项目 |

---

## 📂 .git 目录详解

`.git` 目录是 Git 仓库的核心，存储所有版本控制数据：

```
📁 .git/
├── 📄 HEAD            # 当前所在分支/提交
├── 📄 config          # 仓库配置文件
├── 📄 description     # 仓库描述
├── 📄 index           # 暂存区数据
├── 📁 hooks/          # 钩子脚本目录
│   ├── pre-commit.sample
│   ├── post-commit.sample
│   └── ...
├── 📁 info/           # 仓库信息
│   └── exclude        # 本地排除规则
├── 📁 objects/        # 对象数据库
│   ├── pack/          # 打包的对象
│   └── info/
└── 📁 refs/           # 引用目录
    ├── heads/         # 分支引用
    └── tags/          # 标签引用
```

### 关键文件说明

#### HEAD 文件

```bash
cat .git/HEAD
# 输出：ref: refs/heads/main
# 含义：当前在 main 分支
```

#### config 文件

```bash
cat .git/config
```
```ini
[core]
    repositoryformatversion = 0
    filemode = false
    bare = false
[remote "origin"]
    url = https://github.com/user/repo.git
    fetch = +refs/heads/*:refs/remotes/origin/*
[branch "main"]
    remote = origin
    merge = refs/heads/main
```

---

## ⚠️ 注意事项

### 1. 不要嵌套初始化

```bash
# ❌ 错误：在已有仓库内再次 init
git init
cd subfolder
git init  # 会造成问题！

# ✅ 正确：一个项目只有一个 .git
```

### 2. .git 目录很重要

```bash
# ⚠️ 删除 .git 会丢失所有版本历史！
rm -rf .git  # 危险操作！
```

### 3. 裸仓库（Bare Repository）

```bash
# 创建裸仓库（用于服务器）
git init --bare my-repo.git

# 裸仓库特点：
# - 没有工作区
# - 直接包含 .git 内容
# - 通常用作远程仓库
```

---

## 🎯 实战：完整的初始化流程

```bash
# 1. 创建项目目录
mkdir my-awesome-project
cd my-awesome-project

# 2. 初始化仓库
git init

# 3. 创建 README
echo "# My Awesome Project" > README.md

# 4. 创建 .gitignore
cat > .gitignore << EOF
# 忽略 node_modules
node_modules/

# 忽略临时文件
*.tmp
*.log

# 忽略操作系统文件
.DS_Store
Thumbs.db
EOF

# 5. 添加文件到暂存区
git add README.md .gitignore

# 6. 第一次提交
git commit -m "Initial commit: Add README and .gitignore"

# 7. 查看状态
git status
git log
```

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git init` | 在当前目录创建新仓库 |
| `git init <dir>` | 在指定目录创建新仓库 |
| `git clone <url>` | 克隆远程仓库 |
| `git clone <url> <dir>` | 克隆到指定目录 |

| 目录/文件 | 作用 |
|-----------|------|
| `.git/` | 版本库目录 |
| `.git/HEAD` | 当前分支指针 |
| `.git/config` | 仓库配置 |
| `.git/objects/` | 对象存储 |
| `.git/refs/` | 分支和标签引用 |

---

## ➡️ 下一步

恭喜你完成了 **模块 1: Git 入门基础**！

继续学习 [模块 2: 基本操作](../../2-basic-operations/2.1-tracking-commits/README.md)

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
