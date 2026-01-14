# 3.3 练习题：解决冲突

---

## 📝 基础练习

### 练习 1：制造并解决冲突

按照教程中的示例，创建一个冲突场景，然后解决它。

### 练习 2：理解冲突标记

解释以下冲突标记的含义：

```
<<<<<<< HEAD
function hello() {
  console.log("Hello");
}
=======
function hello() {
  console.log("Hi");
}
>>>>>>> feature
```

---

## 🚀 进阶练习

### 练习 3：放弃合并

使用 `git merge --abort` 放弃一个有冲突的合并。

---

## ✅ 答案

<details>
<summary>练习 2 答案</summary>

- `<<<<<<< HEAD` 到 `=======` 之间是当前分支(main)的内容
- `=======` 到 `>>>>>>> feature` 之间是要合并的分支(feature)的内容
- 需要手动决定保留哪个版本或合并两个版本

</details>

---

> 📖 [返回教程](README.md) | [流程图](diagrams.md)
