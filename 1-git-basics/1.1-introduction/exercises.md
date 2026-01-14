# 1.1 练习题：Git 简介与安装

---

## 📝 基础练习

### 练习 1：检查 Git 安装

执行以下命令并记录输出：

```bash
git --version
```

**预期输出**：类似 `git version 2.xx.x`

---

### 练习 2：配置用户信息

1. 设置你的用户名和邮箱：

```bash
git config --global user.name "你的真实姓名"
git config --global user.email "你的邮箱地址"
```

2. 验证配置是否成功：

```bash
git config user.name
git config user.email
```

---

### 练习 3：查看所有配置

执行以下命令查看 Git 的所有配置：

```bash
git config --list
```

**思考**：找到你刚才设置的 `user.name` 和 `user.email`

---

## 🚀 进阶练习

### 练习 4：配置级别实验

1. 创建一个测试目录并进入：

```bash
mkdir git-test
cd git-test
git init
```

2. 设置一个仓库级别的用户名：

```bash
git config --local user.name "Local Test User"
```

3. 比较不同级别的配置：

```bash
# 查看全局配置
git config --global user.name

# 查看本地配置
git config --local user.name

# 查看最终生效的配置
git config user.name
```

**思考**：最终生效的是哪个？为什么？

---

### 练习 5：探索帮助系统

使用 Git 帮助系统查看 `config` 命令的详细信息：

```bash
# 方法1：简短帮助
git config -h

# 方法2：完整手册
git config --help
```

**任务**：在帮助中找到如何删除一个配置项

---

## 🏆 挑战练习

### 挑战 1：自定义配置

研究并配置以下选项：

```bash
# 1. 设置默认编辑器
git config --global core.editor "你选择的编辑器"

# 2. 设置默认分支名
git config --global init.defaultBranch main

# 3. 配置别名（alias）
git config --global alias.st status
git config --global alias.co checkout
```

完成后验证：
```bash
git st  # 应该等同于 git status
```

---

### 挑战 2：一键设置脚本

创建一个脚本文件 `setup-git.sh`（Linux/Mac）或 `setup-git.bat`（Windows），包含所有推荐的 Git 配置。

**Linux/Mac 示例**：
```bash
#!/bin/bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --global core.editor "code --wait"
git config --global init.defaultBranch main
git config --global color.ui auto
echo "Git 配置完成！"
```

---

## ✅ 参考答案

<details>
<summary>点击查看练习 4 答案</summary>

最终生效的是 `Local Test User`。

原因：Git 配置的优先级是 `local > global > system`，本地配置会覆盖全局配置。

</details>

<details>
<summary>点击查看练习 5 答案</summary>

删除配置项的方法：

```bash
# 使用 --unset 选项
git config --global --unset user.name

# 或者直接编辑配置文件
git config --global --edit
```

</details>

---

## 📊 自我检测

完成以下检查清单：

- [ ] 我已成功安装 Git
- [ ] 我已配置用户名和邮箱
- [ ] 我理解三种配置级别的区别
- [ ] 我知道如何查看 Git 帮助
- [ ] 我可以运行 `git --version` 看到版本号

---

> 📖 [返回教程](README.md) | [查看流程图](diagrams.md)
