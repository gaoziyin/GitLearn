# 3.1 练习题：分支基础

---

## 📝 基础练习

### 练习 1：创建和切换分支

```bash
mkdir branch-practice && cd branch-practice
git init
echo "main content" > main.txt
git add . && git commit -m "initial"

# 创建名为 feature 的分支
# 切换到 feature 分支
# 创建一个文件并提交
# 切换回 main 分支
```

---

### 练习 2：查看分支信息

```bash
git branch
git branch -v
git branch -a
```

---

### 练习 3：删除分支

```bash
# 创建一个测试分支
git branch test-branch

# 删除它
git branch -d test-branch
```

---

## 🚀 进阶练习

### 练习 4：分支实验

1. 创建 `feature-a` 和 `feature-b` 两个分支
2. 分别在两个分支上做不同的修改
3. 观察切换分支时文件的变化

---

## ✅ 答案

<details>
<summary>练习 1 答案</summary>

```bash
git branch feature
git switch feature
echo "feature content" > feature.txt
git add . && git commit -m "add feature"
git switch main
```
</details>

---

> 📖 [返回教程](README.md) | [流程图](diagrams.md)
