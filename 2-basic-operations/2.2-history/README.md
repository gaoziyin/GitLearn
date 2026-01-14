# 2.2 查看历史记录

> 🎯 学习目标：掌握 `git log`、`git show`、`git diff` 查看提交历史和差异

---

## 📜 git log - 查看提交历史

### 基本用法

```bash
git log
```

### 输出解读

```
commit 5d41402abc4b2a76b9719d911017c592 (HEAD -> main)
Author: Your Name <you@example.com>
Date:   Mon Jan 13 10:30:00 2026 +0800

    feat: 添加用户登录功能

commit 3e23e8160039594a33894f6564e1b1348bbd7a
Author: Your Name <you@example.com>
Date:   Sun Jan 12 15:20:00 2026 +0800

    Initial commit
```

每个提交包含：
- **commit hash**：40位SHA-1哈希值，唯一标识
- **Author**：提交者信息
- **Date**：提交时间
- **message**：提交消息

---

## 🎨 log 格式化选项

### 常用选项

```bash
# 单行显示
git log --oneline

# 限制显示数量
git log -n 5
git log -5

# 显示差异
git log -p

# 显示统计信息
git log --stat

# 图形化显示分支
git log --graph

# 组合使用（推荐）
git log --oneline --graph --all
```

### 格式化输出

```bash
# 自定义格式
git log --pretty=format:"%h - %an, %ar : %s"
# 输出：5d41402 - Your Name, 2 hours ago : feat: 添加登录功能
```

格式占位符：

| 占位符 | 含义 |
|--------|------|
| `%H` | 完整 hash |
| `%h` | 简短 hash |
| `%an` | 作者名 |
| `%ae` | 作者邮箱 |
| `%ar` | 相对时间 |
| `%s` | 提交消息 |
| `%d` | 分支/标签引用 |

---

## 🔍 搜索和过滤

### 按作者过滤

```bash
git log --author="Name"
```

### 按时间过滤

```bash
# 指定日期之后
git log --since="2026-01-01"
git log --after="2 weeks ago"

# 指定日期之前
git log --until="2026-01-31"
git log --before="yesterday"
```

### 按内容搜索

```bash
# 搜索提交消息
git log --grep="登录"

# 搜索代码变更（找出谁添加/删除了某行代码）
git log -S"function login"

# 按文件过滤
git log -- path/to/file.js
```

---

## 📋 git show - 查看提交详情

```bash
# 查看最新提交
git show

# 查看指定提交
git show <commit-hash>
git show 5d41402

# 只看文件列表
git show --stat 5d41402

# 查看特定文件在某次提交时的内容
git show 5d41402:src/app.js
```

### 输出内容

```diff
commit 5d41402abc4b2a76b9719d911017c592
Author: Your Name <you@example.com>
Date:   Mon Jan 13 10:30:00 2026 +0800

    feat: 添加用户登录功能

diff --git a/src/login.js b/src/login.js
new file mode 100644
--- /dev/null
+++ b/src/login.js
@@ -0,0 +1,10 @@
+function login(username, password) {
+  // 登录逻辑
+}
```

---

## 🔄 git diff - 查看差异

### 对比区域

```mermaid
graph LR
    WD[工作区] <-->|git diff| SA[暂存区]
    SA <-->|git diff --cached| REPO[版本库]
    WD <-->|git diff HEAD| REPO
```

### 基本用法

```bash
# 工作区 vs 暂存区（未暂存的更改）
git diff

# 暂存区 vs 最后提交（已暂存的更改）
git diff --cached
git diff --staged

# 工作区 vs 最后提交
git diff HEAD

# 对比两个提交
git diff <commit1> <commit2>

# 对比两个分支
git diff main feature
```

### 查看特定文件的差异

```bash
git diff path/to/file.js
git diff HEAD~1 path/to/file.js
```

### 输出解读

```diff
diff --git a/file.txt b/file.txt
index 83baae6..d670460 100644
--- a/file.txt                    # 原始文件
+++ b/file.txt                    # 修改后的文件
@@ -1,3 +1,4 @@                   # 位置标记：原第1行开始共3行，新第1行开始共4行
 line 1                           # 未变（空格开头）
-line 2                           # 删除的行（减号）
+line 2 modified                  # 新增的行（加号）
+new line                         # 新增的行
 line 3
```

### 统计模式

```bash
# 只显示文件名
git diff --name-only

# 显示统计（增删行数）
git diff --stat

# 单词级别对比
git diff --word-diff
```

---

## 📊 引用简写

Git 提供了方便的引用简写：

| 引用 | 含义 |
|------|------|
| `HEAD` | 当前提交 |
| `HEAD~1` 或 `HEAD^` | 上一个提交 |
| `HEAD~2` | 上上个提交 |
| `HEAD~n` | 往前第 n 个提交 |
| `main@{yesterday}` | 昨天的 main 分支状态 |

```bash
# 查看上个提交的内容
git show HEAD~1

# 对比最近两次提交
git diff HEAD~1 HEAD
```

---

## 🎯 实用场景

### 场景 1：查看某个文件的修改历史

```bash
git log -p -- src/app.js
```

### 场景 2：找出谁写了某行代码

```bash
git log -S"function processData" --oneline
```

### 场景 3：查看今天的提交

```bash
git log --since="today" --oneline
```

### 场景 4：美观的历史图

```bash
git log --oneline --graph --all --decorate
```

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git log` | 查看提交历史 |
| `git log --oneline` | 单行简洁显示 |
| `git log --graph` | 图形化显示分支 |
| `git log -p` | 显示每次提交的差异 |
| `git show <hash>` | 查看某次提交详情 |
| `git diff` | 工作区 vs 暂存区 |
| `git diff --cached` | 暂存区 vs 版本库 |
| `git diff HEAD` | 工作区 vs 版本库 |

---

## ➡️ 下一步

继续学习 [2.3 撤销与回退](../2.3-undo-reset/README.md)

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
