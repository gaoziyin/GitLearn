# 2.1 练习题：文件追踪与提交

---

## 📝 基础练习

### 练习 1：基本提交流程

1. 创建一个新仓库
2. 创建一个 `index.html` 文件
3. 添加到暂存区并提交

```bash
# 写出你的命令：
mkdir practice-commit
cd practice-commit
git init

# 创建文件
echo "<html><body>Hello</body></html>" > index.html

# 添加并提交（写出命令）

```

---

### 练习 2：理解 git status 输出

执行以下操作，并解释每一步 `git status` 的输出：

```bash
mkdir status-practice
cd status-practice
git init

# 步骤1
echo "line 1" > file.txt
git status  # 解释这里的输出

# 步骤2
git add file.txt
git status  # 解释这里的输出

# 步骤3
git commit -m "first commit"
git status  # 解释这里的输出

# 步骤4
echo "line 2" >> file.txt
git status  # 解释这里的输出
```

---

### 练习 3：简洁状态模式

对比以下两个命令的输出：

```bash
git status
git status -s
```

解释简洁模式中的符号含义（如 `M`、`A`、`??`）

---

## 🚀 进阶练习

### 练习 4：.gitignore 配置

1. 创建一个新仓库
2. 创建以下文件结构：
   ```
   project/
   ├── src/
   │   └── main.js
   ├── node_modules/
   │   └── package.js
   ├── .env
   ├── debug.log
   └── README.md
   ```
3. 配置 `.gitignore`，使 `node_modules/`、`.env`、`*.log` 被忽略
4. 验证哪些文件会被提交

```bash
# 创建结构
mkdir project && cd project
git init
mkdir src node_modules
echo "console.log('main')" > src/main.js
echo "const pkg = {}" > node_modules/package.js
echo "SECRET=123" > .env
echo "debug info" > debug.log
echo "# Project" > README.md

# 创建 .gitignore（写出内容）
cat > .gitignore << EOF

EOF

# 验证
git status
```

---

### 练习 5：交互式添加

1. 修改一个文件，添加多行内容
2. 使用 `git add -p` 选择性地添加部分更改

```bash
# 准备
mkdir interactive-test && cd interactive-test
git init
echo "line 1" > file.txt
git add file.txt && git commit -m "initial"

# 添加多行
cat >> file.txt << EOF
line 2
line 3
line 4
EOF

# 交互式添加
git add -p
# 尝试使用 y, n, s 等选项
```

---

### 练习 6：修改最后一次提交

1. 创建一个提交
2. 发现遗漏了一个文件
3. 使用 `--amend` 将遗漏的文件添加到上次提交

```bash
mkdir amend-test && cd amend-test
git init

echo "main file" > main.txt
git add main.txt
git commit -m "add main and config"  # 糟糕，忘了 config.txt

echo "config" > config.txt
# 将 config.txt 添加到上次提交（写出命令）

```

---

## 🏆 挑战练习

### 挑战 1：完整项目初始化

创建一个完整的前端项目并正确配置忽略规则：

```bash
# 1. 创建项目结构
mkdir my-frontend-project
cd my-frontend-project
git init

# 2. 创建业务代码
mkdir -p src/components src/styles
echo "export default App" > src/App.js
echo "export default Header" > src/components/Header.js
echo "body { margin: 0 }" > src/styles/global.css

# 3. 模拟构建产物和依赖
mkdir -p node_modules/.package dist
echo "{}" > node_modules/.package/index.js
echo "bundled" > dist/bundle.js

# 4. 模拟敏感文件
echo "API_KEY=secret123" > .env
echo "LOCAL_DB=xxx" > .env.local

# 5. 创建 .gitignore（完整配置）

# 6. 创建 README.md

# 7. 一次性添加并提交

# 8. 验证提交内容
git log --stat
```

---

### 挑战 2：理解暂存区快照

理解暂存区保存的是快照而非引用：

```bash
mkdir snapshot-test && cd snapshot-test
git init

# 创建并暂存
echo "version 1" > file.txt
git add file.txt

# 修改文件（暂存区保存的还是 version 1）
echo "version 2" > file.txt

# 查看状态
git status
# 为什么 file.txt 同时出现在 "staged" 和 "not staged" 中？

# 查看暂存区的内容
git diff --cached

# 查看工作区的修改
git diff

# 现在提交，只会提交 "version 1"
git commit -m "this commits version 1"
git status

# file.txt 现在是什么状态？为什么？
```

---

### 挑战 3：批量处理

编写一个脚本，完成以下操作：

1. 创建 100 个测试文件
2. 只添加偶数编号的文件
3. 提交这些文件
4. 验证奇数编号的文件仍未被跟踪

---

## ✅ 参考答案

<details>
<summary>点击查看练习 4 .gitignore 内容</summary>

```gitignore
# 依赖目录
node_modules/

# 环境变量文件
.env
.env.local
.env.*.local

# 日志文件
*.log
```

</details>

<details>
<summary>点击查看练习 6 命令</summary>

```bash
# 添加遗漏的文件到暂存区
git add config.txt

# 修改上次提交，将新文件加入
git commit --amend --no-edit
# --no-edit 表示保持原来的提交消息不变
```

</details>

<details>
<summary>点击查看挑战 2 答案</summary>

**为什么 file.txt 同时出现在两个区域？**

- 暂存区保存的是 `git add` **那一刻**的文件内容（version 1）
- 工作区当前内容是 version 2
- Git 分别对比：
  - 暂存区 vs 上次提交 → "staged"
  - 工作区 vs 暂存区 → "not staged"

**提交后 file.txt 是什么状态？**

- 状态：已修改 (Modified)
- 因为：提交了 version 1，但工作区是 version 2

</details>

---

## 📊 自我检测

完成以下检查清单：

- [ ] 我能正确使用 `git status` 查看文件状态
- [ ] 我能使用 `git add` 添加文件到暂存区
- [ ] 我能使用 `git commit` 提交更改
- [ ] 我理解如何配置 `.gitignore` 文件
- [ ] 我知道如何修改最后一次提交

---

> 📖 [返回教程](README.md) | [查看流程图](diagrams.md)
