# 1.3 练习题：创建第一个仓库

---

## 📝 基础练习

### 练习 1：创建本地仓库

1. 创建一个名为 `practice-repo` 的目录
2. 在该目录中初始化 Git 仓库
3. 验证 `.git` 目录是否创建成功

```bash
# 写出你的命令：

```

---

### 练习 2：查看 HEAD 文件

1. 进入刚才创建的仓库
2. 查看 `.git/HEAD` 文件内容
3. 解释这个文件的含义

```bash
# 查看命令：
cat .git/HEAD

# 输出是什么？含义是什么？

```

---

### 练习 3：克隆练习仓库

克隆以下公开学习仓库：

```bash
git clone https://github.com/octocat/Hello-World.git
```

完成后：
1. 进入克隆的目录
2. 查看 `git remote -v` 的输出
3. 查看 `git log --oneline` 的输出

---

## 🚀 进阶练习

### 练习 4：对比 init 和 clone

分别创建两个仓库并对比：

```bash
# 方式1：init 创建
mkdir repo-init
cd repo-init
git init
git remote -v

# 方式2：clone 创建
cd ..
git clone https://github.com/octocat/Hello-World.git repo-clone
cd repo-clone
git remote -v
```

**问题**：两种方式创建的仓库，`git remote -v` 的输出有什么区别？

---

### 练习 5：探索 .git 目录

1. 创建一个新仓库
2. 列出 `.git` 目录的所有内容
3. 创建一个提交
4. 再次列出 `.git` 目录
5. 观察 `objects` 目录的变化

```bash
# 步骤1-2
mkdir explore-git
cd explore-git
git init
ls -la .git/
ls -la .git/objects/

# 步骤3-5
echo "Hello" > test.txt
git add test.txt
git commit -m "first commit"
ls -la .git/objects/
```

**问题**：提交后 `objects` 目录增加了什么？

---

### 练习 6：理解仓库配置

1. 创建一个新仓库
2. 查看仓库配置
3. 添加一个远程仓库
4. 再次查看配置，观察变化

```bash
mkdir config-test
cd config-test
git init

# 查看配置
cat .git/config

# 添加远程仓库
git remote add origin https://github.com/yourusername/test.git

# 再次查看配置
cat .git/config
```

---

## 🏆 挑战练习

### 挑战 1：完整项目初始化

创建一个完整的项目结构：

```bash
# 1. 创建项目目录
mkdir my-web-project
cd my-web-project

# 2. 初始化 Git
git init

# 3. 创建项目结构
mkdir src css js
echo "<!DOCTYPE html><html><head></head><body></body></html>" > index.html
echo "/* styles */" > css/style.css
echo "// main script" > js/main.js

# 4. 创建 .gitignore
cat > .gitignore << EOF
node_modules/
*.log
.DS_Store
EOF

# 5. 创建 README.md
cat > README.md << EOF
# My Web Project

This is my first web project managed by Git.
EOF

# 6. 提交所有文件
git add .
git commit -m "Initial commit: Project structure"

# 7. 验证
git status
git log
```

---

### 挑战 2：裸仓库实验

创建一个裸仓库并理解其用途：

```bash
# 1. 创建普通仓库
mkdir normal-repo
cd normal-repo
git init
ls -la

# 2. 创建裸仓库
cd ..
git init --bare bare-repo.git
ls -la bare-repo.git

# 3. 对比目录结构
```

**问题**：
1. 裸仓库和普通仓库的目录结构有什么区别？
2. 裸仓库适合什么场景？

---

### 挑战 3：模拟团队协作

模拟一个简单的团队协作场景：

```bash
# 1. 创建"服务器"仓库
git init --bare server-repo.git

# 2. 开发者A克隆仓库
git clone server-repo.git developer-a
cd developer-a
echo "Hello from A" > file-a.txt
git add file-a.txt
git commit -m "Developer A's first commit"
git push origin main

# 3. 开发者B克隆仓库
cd ..
git clone server-repo.git developer-b
cd developer-b
cat file-a.txt  # 能看到A的文件吗？
```

---

## ✅ 参考答案

<details>
<summary>点击查看练习 1 答案</summary>

```bash
mkdir practice-repo
cd practice-repo
git init
ls -la .git  # 应该能看到 .git 目录
```

</details>

<details>
<summary>点击查看练习 4 答案</summary>

**区别**：
- `git init` 创建的仓库：`git remote -v` 没有输出（无远程仓库）
- `git clone` 创建的仓库：自动配置了 `origin` 远程仓库

```
origin  https://github.com/octocat/Hello-World.git (fetch)
origin  https://github.com/octocat/Hello-World.git (push)
```

</details>

<details>
<summary>点击查看挑战 2 答案</summary>

**区别**：
- 普通仓库：有工作区（项目文件）+ `.git` 目录
- 裸仓库：只有 `.git` 目录的内容，没有工作区

**适用场景**：
裸仓库通常用作服务器端的中央仓库（如 GitHub/GitLab 上的仓库），因为：
1. 不需要工作区来编辑文件
2. 节省空间
3. 只用于同步和存储代码

</details>

---

## 📊 自我检测

完成以下检查清单：

- [ ] 我能使用 `git init` 创建新仓库
- [ ] 我能使用 `git clone` 克隆仓库
- [ ] 我理解 `.git` 目录的作用
- [ ] 我知道 `HEAD` 文件代表什么
- [ ] 我了解裸仓库和普通仓库的区别

---

> 📖 [返回教程](README.md) | [查看流程图](diagrams.md)
