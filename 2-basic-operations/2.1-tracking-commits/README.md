# 2.1 文件追踪与提交

> 🎯 学习目标：掌握 `git add`、`git commit`、`git status` 的使用，理解 `.gitignore` 配置

---

## 📚 核心命令概览

| 命令 | 作用 | 比喻 |
|------|------|------|
| `git status` | 查看当前状态 | 📋 检查待办清单 |
| `git add` | 添加到暂存区 | 📦 放入购物车 |
| `git commit` | 提交到版本库 | 💳 结账确认 |

---

## 🔍 git status - 查看状态

`git status` 是最常用的命令，显示文件的当前状态：

```bash
git status
```

### 输出解读

```bash
On branch main                              # 当前分支

Changes to be committed:                    # 🟢 已暂存，等待提交
  (use "git restore --staged <file>..." to unstage)
        new file:   staged-file.txt

Changes not staged for commit:              # 🔴 已修改，未暂存
  (use "git add <file>..." to update what will be committed)
        modified:   modified-file.txt

Untracked files:                            # 🔴 未跟踪的新文件
  (use "git add <file>..." to include in what will be committed)
        new-file.txt
```

### 简洁模式

```bash
git status -s    # 简洁输出
git status -sb   # 带分支信息的简洁输出
```

简洁输出符号说明：
```
 M file.txt    # 已修改，未暂存
M  file.txt    # 已修改，已暂存
MM file.txt    # 暂存后又修改
A  file.txt    # 新文件，已暂存
?? file.txt    # 未跟踪
```

---

## ➕ git add - 添加到暂存区

### 基本用法

```bash
# 添加单个文件
git add filename.txt

# 添加多个文件
git add file1.txt file2.txt

# 添加目录下所有文件
git add src/

# 添加所有更改（最常用）
git add .

# 添加所有更改（包括删除）
git add -A
git add --all
```

### 交互式添加

```bash
# 逐个确认添加
git add -p

# 输出示例
# Stage this hunk [y,n,q,a,d,e,?]?
# y = 添加这块
# n = 不添加
# s = 分割成更小的块
# q = 退出
```

### add 的不同选项对比

| 命令 | 新文件 | 修改 | 删除 |
|------|--------|------|------|
| `git add .` | ✓ | ✓ | ✓ |
| `git add -A` | ✓ | ✓ | ✓ |
| `git add -u` | ✗ | ✓ | ✓ |

---

## 📝 git commit - 提交更改

### 基本用法

```bash
# 提交并写入消息（推荐）
git commit -m "提交消息"

# 打开编辑器写详细消息
git commit

# 添加并提交已跟踪的文件（跳过暂存区）
git commit -a -m "消息"
git commit -am "消息"
```

### 提交消息规范

```bash
# 格式
# <类型>: <简短描述>
#
# <详细描述>（可选）

# 示例
git commit -m "feat: 添加用户登录功能"
git commit -m "fix: 修复首页加载缓慢问题"
git commit -m "docs: 更新 README 安装说明"
```

常用类型前缀：

| 类型 | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | 修复 bug |
| `docs` | 文档更新 |
| `style` | 代码格式（不影响功能） |
| `refactor` | 重构代码 |
| `test` | 测试相关 |
| `chore` | 构建/工具相关 |

### 修改最后一次提交

```bash
# 修改提交消息
git commit --amend -m "新的提交消息"

# 添加遗漏的文件到上次提交
git add forgotten-file.txt
git commit --amend --no-edit
```

---

## 🚫 .gitignore - 忽略文件

`.gitignore` 文件告诉 Git 哪些文件不需要跟踪：

### 创建 .gitignore

```bash
# 项目根目录创建
touch .gitignore
```

### 语法规则

```gitignore
# 这是注释

# 忽略所有 .log 文件
*.log

# 忽略 node_modules 目录
node_modules/

# 忽略所有 .tmp 文件
*.tmp

# 忽略 build 目录
build/
dist/

# 忽略特定文件
secret.txt
.env

# 忽略目录中的特定类型
**/test/*.js

# 但不忽略这个文件（取反）
!important.log

# 忽略根目录下的 TODO 文件（不是子目录的）
/TODO

# 忽略所有 .a 文件
*.a
# 但跟踪 lib.a
!lib.a
```

### 常用 .gitignore 模板

```gitignore
# ===== Node.js 项目 =====
node_modules/
npm-debug.log
.env

# ===== Python 项目 =====
__pycache__/
*.py[cod]
venv/
.env

# ===== IDE 文件 =====
.idea/
.vscode/
*.swp

# ===== 操作系统文件 =====
.DS_Store
Thumbs.db

# ===== 构建产物 =====
build/
dist/
*.min.js
```

### 查看被忽略的文件

```bash
# 查看哪些文件被忽略
git status --ignored

# 检查某个文件为什么被忽略
git check-ignore -v filename.txt
```

### 忽略已跟踪的文件

```bash
# 如果文件已经被跟踪，需要先取消跟踪
git rm --cached filename.txt

# 然后添加到 .gitignore
echo "filename.txt" >> .gitignore
```

---

## 🎯 完整工作流程示例

```bash
# 1. 查看当前状态
git status

# 2. 编辑文件
echo "Hello World" > hello.txt

# 3. 查看状态（新文件，未跟踪）
git status

# 4. 添加到暂存区
git add hello.txt

# 5. 查看状态（已暂存）
git status

# 6. 提交
git commit -m "feat: 添加 hello.txt 文件"

# 7. 查看状态（工作区干净）
git status
```

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git status` | 查看工作区和暂存区状态 |
| `git status -s` | 简洁模式查看状态 |
| `git add <file>` | 添加文件到暂存区 |
| `git add .` | 添加所有更改到暂存区 |
| `git commit -m "msg"` | 提交暂存区到版本库 |
| `git commit --amend` | 修改最近一次提交 |

| 配置 | 作用 |
|------|------|
| `.gitignore` | 指定不需要跟踪的文件 |
| `*.log` | 忽略所有 .log 文件 |
| `!file` | 取反，不忽略 file |
| `dir/` | 忽略整个目录 |

---

## ➡️ 下一步

继续学习 [2.2 查看历史记录](../2.2-history/README.md)

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
