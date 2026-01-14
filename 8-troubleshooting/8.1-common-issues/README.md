# 8.1 常见问题解决

> 🎯 学习目标：掌握 Git 常见问题的解决方法

---

## 🔧 常见问题

### 1. 找回丢失的提交

```bash
git reflog
git reset --hard HEAD@{n}
```

### 2. 撤销已推送的提交

```bash
git revert <commit>
git push
```

### 3. 合并冲突太多，想放弃

```bash
git merge --abort
git rebase --abort
```

### 4. 修改历史提交消息

```bash
git rebase -i HEAD~3
# 将 pick 改为 reword
```

### 5. 删除敏感文件的历史

```bash
git filter-branch --force --index-filter \
  "git rm --cached --ignore-unmatch <file>"
```

---

## 📝 救命命令

| 场景 | 命令 |
|------|------|
| 查看操作历史 | `git reflog` |
| 恢复到之前状态 | `git reset --hard HEAD@{n}` |
| 放弃合并 | `git merge --abort` |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
