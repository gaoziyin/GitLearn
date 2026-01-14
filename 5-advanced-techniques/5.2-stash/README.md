# 5.2 Stash 暂存

> 🎯 学习目标：使用 `git stash` 临时保存工作进度

---

## 📚 什么是 Stash？

当你需要切换分支但又不想提交当前工作时，可以用 stash 暂存。

---

## 🔧 基本命令

```bash
# 暂存当前更改
git stash

# 暂存并添加说明
git stash push -m "说明信息"

# 查看暂存列表
git stash list

# 恢复最近的暂存
git stash pop

# 恢复但保留暂存
git stash apply

# 删除暂存
git stash drop

# 清空所有暂存
git stash clear
```

---

## 🎯 使用场景

1. 需要紧急切换分支修 bug
2. 想拉取远程更新但本地有修改
3. 暂时保存实验性代码

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git stash` | 暂存更改 |
| `git stash pop` | 恢复并删除 |
| `git stash list` | 查看列表 |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
