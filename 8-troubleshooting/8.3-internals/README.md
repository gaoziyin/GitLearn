# 8.3 Git 内部原理

> 🎯 学习目标：理解 Git 内部工作原理

---

## 📚 Git 对象类型

| 对象 | 作用 |
|------|------|
| blob | 存储文件内容 |
| tree | 存储目录结构 |
| commit | 存储提交信息 |
| tag | 存储标签信息 |

---

## 🔍 底层命令

```bash
# 查看对象类型
git cat-file -t <hash>

# 查看对象内容
git cat-file -p <hash>

# 查看 HEAD
cat .git/HEAD

# 查看分支引用
cat .git/refs/heads/main
```

---

## 📊 对象存储

```mermaid
graph TD
    COMMIT["Commit"] --> TREE["Tree"]
    TREE --> BLOB1["Blob: file1"]
    TREE --> BLOB2["Blob: file2"]
    TREE --> SUBTREE["Tree: subdir"]
    SUBTREE --> BLOB3["Blob: file3"]
```

---

## 📝 关键概念

- **所有对象通过 SHA-1 哈希标识**
- **对象内容不可变**
- **分支只是指向 commit 的指针**
- **HEAD 指向当前分支**

---

## 🎉 恭喜完成！

你已完成 Git 从入门到精通的全部学习！

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
