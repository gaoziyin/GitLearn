# 2.2 练习题：查看历史记录

---

## 📝 基础练习

### 练习 1：创建测试历史

首先创建一些提交历史用于练习：

```bash
mkdir history-practice
cd history-practice
git init

# 创建多次提交
echo "version 1" > file.txt
git add file.txt
git commit -m "feat: initial version"

echo "version 2" >> file.txt
git commit -am "feat: add version 2"

echo "version 3" >> file.txt
git commit -am "fix: update to version 3"

echo "version 4" >> file.txt
git commit -am "docs: add version 4"

# 查看历史
git log
```

---

### 练习 2：log 格式化

使用不同的格式查看历史：

```bash
# 1. 默认格式
git log

# 2. 单行格式
git log --oneline

# 3. 带统计信息
git log --stat

# 4. 带差异
git log -p

# 5. 限制数量
git log -2
```

比较各种格式的输出，记录你的观察。

---

### 练习 3：git show 使用

```bash
# 查看最新提交
git show

# 查看上一个提交
git show HEAD~1

# 只查看文件列表
git show --stat HEAD

# 查看特定提交的特定文件
git show HEAD:file.txt
```

---

## 🚀 进阶练习

### 练习 4：git diff 三区对比

理解 diff 对比的三个区域：

```bash
# 准备
mkdir diff-practice
cd diff-practice
git init
echo "line 1" > file.txt
git add file.txt
git commit -m "initial"

# 场景1：修改但不暂存
echo "line 2" >> file.txt
git diff           # 工作区 vs 暂存区 → 应该有输出
git diff --cached  # 暂存区 vs 版本库 → 应该无输出

# 场景2：暂存更改
git add file.txt
git diff           # 应该无输出
git diff --cached  # 应该有输出

# 场景3：暂存后继续修改
echo "line 3" >> file.txt
git diff           # 显示 line 3（未暂存的）
git diff --cached  # 显示 line 2（已暂存的）
git diff HEAD      # 显示 line 2 和 line 3
```

绘制出三个区域的内容变化图。

---

### 练习 5：搜索提交历史

```bash
# 创建测试数据
mkdir search-practice
cd search-practice
git init

echo "function login() {}" > auth.js
git add auth.js
git commit -m "feat: add login function"

echo "function logout() {}" >> auth.js
git commit -am "feat: add logout function"

echo "function register() {}" >> auth.js
git commit -am "feat: add register function"

# 练习搜索
# 1. 搜索包含 "login" 的提交消息
git log --grep="login"

# 2. 搜索添加了 "logout" 代码的提交
git log -S"logout"

# 3. 查看 auth.js 文件的历史
git log -- auth.js
```

---

### 练习 6：对比提交差异

```bash
# 对比最近两次提交
git diff HEAD~1 HEAD

# 对比第一次和最后一次提交
git log --oneline  # 找到第一次提交的 hash
git diff <first-hash> HEAD
```

---

## 🏆 挑战练习

### 挑战 1：创建漂亮的 log 别名

创建一个美观的 git log 别名：

```bash
git config --global alias.lg "log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit"

# 使用
git lg
```

---

### 挑战 2：调查代码历史

模拟一个 bug 调查场景：

```bash
# 创建项目历史
mkdir bug-investigation
cd bug-investigation
git init

echo "price = 100" > calculator.js
git add calculator.js
git commit -m "feat: add initial price"

echo "discount = 0.1" >> calculator.js
git commit -am "feat: add discount"

# 模拟引入 bug
sed -i 's/0.1/0.01/' calculator.js  # 错误地改成了 0.01
git commit -am "fix: adjust discount"

echo "total = price * (1 - discount)" >> calculator.js
git commit -am "feat: calculate total"

# 使用 git 工具找出是哪次提交引入了问题
# 提示：使用 git log -p 或 git log -S
```

---

### 挑战 3：分析 diff 输出

解读以下 diff 输出：

```diff
diff --git a/app.js b/app.js
index 83baae6..d670460 100644
--- a/app.js
+++ b/app.js
@@ -1,5 +1,6 @@
 function main() {
-    console.log("Hello");
+    console.log("Hello World");
+    console.log("Welcome!");
     start();
 }
```

问题：
1. 修改了哪个文件？
2. 删除了什么内容？
3. 添加了什么内容？
4. `@@ -1,5 +1,6 @@` 是什么意思？

---

## ✅ 参考答案

<details>
<summary>点击查看练习 4 图解</summary>

```
执行顺序及内容变化：

初始状态：
工作区: "line 1"
暂存区: "line 1"  
版本库: "line 1"

添加 line 2 后（未暂存）：
工作区: "line 1\nline 2"  ← 新增
暂存区: "line 1"
版本库: "line 1"
git diff 显示: +line 2

git add 后：
工作区: "line 1\nline 2"
暂存区: "line 1\nline 2"  ← 更新
版本库: "line 1"
git diff --cached 显示: +line 2

添加 line 3 后：
工作区: "line 1\nline 2\nline 3"  ← 新增
暂存区: "line 1\nline 2"
版本库: "line 1"
git diff 显示: +line 3
git diff --cached 显示: +line 2
git diff HEAD 显示: +line 2, +line 3
```

</details>

<details>
<summary>点击查看挑战 3 答案</summary>

1. **修改的文件**：`app.js`
2. **删除的内容**：`console.log("Hello");`
3. **添加的内容**：
   - `console.log("Hello World");`
   - `console.log("Welcome!");`
4. **@@ -1,5 +1,6 @@ 含义**：
   - `-1,5`：原文件从第1行开始，共5行
   - `+1,6`：新文件从第1行开始，共6行

</details>

---

## 📊 自我检测

完成以下检查清单：

- [ ] 我能使用 `git log` 查看提交历史
- [ ] 我能使用 `--oneline` 简化输出
- [ ] 我能使用 `git show` 查看提交详情
- [ ] 我理解 `git diff` 的三种对比方式
- [ ] 我能搜索和过滤提交历史

---

> 📖 [返回教程](README.md) | [查看流程图](diagrams.md)
