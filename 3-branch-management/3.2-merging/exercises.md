# 3.2 练习题：分支合并

---

## 📝 基础练习

### 练习 1：Fast-forward 合并

```bash
git init merge-test && cd merge-test
echo "main" > main.txt && git add . && git commit -m "main"

git switch -c feature
echo "feature" > feature.txt && git add . && git commit -m "feature"

git switch main
git merge feature
git log --oneline --graph
```

---

### 练习 2：三方合并

在 main 和 feature 分支都有新提交的情况下合并。

---

### 练习 3：--no-ff 选项

```bash
git switch -c feature2
# 做一些提交
git switch main
git merge --no-ff feature2
git log --oneline --graph
```

---

## ✅ 答案

<details>
<summary>练习 2 提示</summary>

需要在两个分支上分别创建提交，然后合并会自动创建合并提交。
</details>

---

> 📖 [返回教程](README.md) | [流程图](diagrams.md)
