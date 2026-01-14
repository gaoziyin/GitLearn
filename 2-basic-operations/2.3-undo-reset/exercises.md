# 2.3 练习题：撤销与回退

---

## 📝 基础练习

### 练习 1：撤销工作区修改

```bash
mkdir undo-practice && cd undo-practice
git init
echo "original" > file.txt
git add file.txt && git commit -m "initial"

# 修改文件
echo "wrong change" > file.txt

# 撤销修改（写出命令）

# 验证
cat file.txt  # 应该显示 "original"
```

---

### 练习 2：取消暂存

```bash
echo "secret" > password.txt
git add password.txt

# 取消暂存（写出命令）

git status  # 应该显示未跟踪
```

---

### 练习 3：理解 reset 模式

```bash
mkdir reset-test && cd reset-test
git init
echo "v1" > file.txt && git add . && git commit -m "v1"
echo "v2" > file.txt && git add . && git commit -m "v2"
echo "v3" > file.txt && git add . && git commit -m "v3"

# 使用不同模式回退，观察差异
git reset --soft HEAD~1
git status  # 观察状态
```

---

## 🚀 进阶练习

### 练习 4：reset vs revert 对比

分别使用 reset 和 revert 撤销提交，对比历史变化。

### 练习 5：使用 reflog 恢复

```bash
git reset --hard HEAD~2
git reflog  # 找到之前的 HEAD
git reset --hard HEAD@{1}  # 恢复
```

---

## ✅ 答案

<details>
<summary>练习 1 答案</summary>

```bash
git restore file.txt
```
</details>

<details>
<summary>练习 2 答案</summary>

```bash
git restore --staged password.txt
```
</details>

---

> 📖 [返回教程](README.md) | [流程图](diagrams.md)
