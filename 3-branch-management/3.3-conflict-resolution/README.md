# 3.3 解决冲突

> 🎯 学习目标：理解冲突产生原因，掌握解决冲突的方法

---

## ⚠️ 什么是冲突？

当两个分支修改了同一文件的同一位置时，Git 无法自动合并，产生冲突。

---

## 🔍 冲突标记

```
<<<<<<< HEAD
当前分支的内容
=======
要合并分支的内容
>>>>>>> feature
```

---

## 🛠️ 解决冲突步骤

### 1. 执行合并，发现冲突

```bash
git merge feature
# CONFLICT (content): Merge conflict in file.txt
```

### 2. 查看冲突文件

```bash
git status
```

### 3. 手动编辑冲突文件

删除冲突标记，保留正确内容。

### 4. 标记为已解决

```bash
git add <file>
```

### 5. 完成合并

```bash
git commit
```

---

## 🎯 实战示例

```bash
# 创建冲突场景
git init conflict-demo && cd conflict-demo
echo "line 1" > file.txt
git add . && git commit -m "initial"

git switch -c feature
echo "feature change" > file.txt
git commit -am "feature"

git switch main
echo "main change" > file.txt
git commit -am "main"

# 合并产生冲突
git merge feature

# 解决冲突
# 编辑 file.txt，删除标记，保留需要的内容
git add file.txt
git commit -m "resolve conflict"
```

---

## 💡 使用工具解决

```bash
# 使用配置的合并工具
git mergetool

# 放弃合并
git merge --abort
```

---

## 📝 本章小结

| 步骤 | 命令 |
|------|------|
| 查看冲突 | `git status` |
| 解决后添加 | `git add <file>` |
| 完成合并 | `git commit` |
| 放弃合并 | `git merge --abort` |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
