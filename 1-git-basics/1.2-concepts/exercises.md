# 1.2 练习题：Git 基本概念

---

## 📝 基础练习

### 练习 1：识别文件状态

在一个 Git 仓库中，执行以下操作后，判断文件处于什么状态：

1. 创建一个新文件 `test.txt`
2. 执行 `git add test.txt`
3. 执行 `git commit -m "add test"`
4. 修改 `test.txt` 的内容

**问题**：在每一步后，文件分别处于什么状态？

---

### 练习 2：查看工作区状态

1. 创建一个新目录并初始化 Git 仓库：

```bash
mkdir concept-practice
cd concept-practice
git init
```

2. 创建三个文件：

```bash
echo "file 1" > file1.txt
echo "file 2" > file2.txt
echo "file 3" > file3.txt
```

3. 只将 `file1.txt` 添加到暂存区：

```bash
git add file1.txt
```

4. 查看状态：

```bash
git status
```

**问题**：`git status` 的输出中，哪些文件显示为绿色（暂存）？哪些显示为红色（未跟踪）？

---

### 练习 3：理解三个区域

回答以下问题：

1. `.git` 目录属于哪个区域？
2. 我直接用 VS Code 编辑的文件属于哪个区域？
3. 执行 `git add` 后，文件会进入哪个区域？

---

## 🚀 进阶练习

### 练习 4：暂存区操作

1. 创建测试环境：

```bash
mkdir staging-test
cd staging-test
git init
echo "version 1" > test.txt
git add test.txt
git commit -m "initial commit"
```

2. 修改文件并观察状态变化：

```bash
# 修改文件
echo "version 2" > test.txt
git status  # 观察状态

# 添加到暂存区
git add test.txt
git status  # 观察状态

# 再次修改文件
echo "version 3" > test.txt
git status  # 观察状态
```

**问题**：最后的 `git status` 输出中，为什么同一个文件同时出现在暂存区和工作区变更中？

---

### 练习 5：探索 .git 目录

1. 初始化一个新仓库：

```bash
mkdir explore-git
cd explore-git
git init
```

2. 查看 `.git` 目录结构：

```bash
# Windows
dir .git

# Mac/Linux
ls -la .git
```

3. 创建一个提交并再次查看：

```bash
echo "hello" > test.txt
git add test.txt
git commit -m "first commit"
ls -la .git/objects/
```

**思考**：提交后 `.git/objects/` 目录有什么变化？

---

## 🏆 挑战练习

### 挑战 1：完整工作流程

按照以下步骤操作，并在每一步使用 `git status` 观察变化：

```bash
# 1. 初始化仓库
mkdir workflow-challenge
cd workflow-challenge
git init

# 2. 创建文件（未跟踪状态）
echo "line 1" > story.txt
git status

# 3. 添加到暂存区（已暂存状态）
git add story.txt
git status

# 4. 提交（已提交状态）
git commit -m "Chapter 1"
git status

# 5. 修改文件（已修改状态）
echo "line 2" >> story.txt
git status

# 6. 添加并提交
git add story.txt
git commit -m "Chapter 2"
git status
```

画出每一步的状态流转图。

---

### 挑战 2：同时管理多个文件状态

创建一个场景，同时存在以下状态的文件：
- 一个已暂存的新文件
- 一个已修改未暂存的文件
- 一个未跟踪的文件

然后截图或记录 `git status` 的输出。

---

## ✅ 参考答案

<details>
<summary>点击查看练习 1 答案</summary>

1. 创建新文件后 → **未跟踪 (Untracked)**
2. `git add` 后 → **已暂存 (Staged)**
3. `git commit` 后 → **已提交 (Committed)**，工作区干净
4. 修改文件后 → **已修改 (Modified)**

</details>

<details>
<summary>点击查看练习 3 答案</summary>

1. `.git` 目录属于 **版本库 (Repository)**
2. 直接编辑的文件属于 **工作区 (Working Directory)**
3. `git add` 后文件进入 **暂存区 (Staging Area)**

</details>

<details>
<summary>点击查看练习 4 答案</summary>

同一个文件同时出现在两个区域，是因为：
- **暂存区**：保存的是执行 `git add` 时的 "version 2"
- **工作区**：当前内容是 "version 3"

Git 分别记录了暂存区的快照和工作区的当前状态，所以会同时提示：
- "Changes to be committed"（version 2 等待提交）
- "Changes not staged for commit"（version 3 尚未暂存）

</details>

---

## 📊 自我检测

完成以下检查清单：

- [ ] 我理解工作区、暂存区、版本库的区别
- [ ] 我能说出文件的三种状态
- [ ] 我知道 `git add` 和 `git commit` 分别把文件移动到哪里
- [ ] 我理解为什么需要暂存区
- [ ] 我知道 `.git` 目录是版本库

---

> 📖 [返回教程](README.md) | [查看流程图](diagrams.md)
