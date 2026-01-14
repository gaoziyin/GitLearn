# 2.3 撤销与回退

> 🎯 学习目标：掌握 `git restore`、`git reset`、`git revert` 的使用

---

## 📚 撤销操作概览

| 场景 | 命令 |
|------|------|
| 撤销工作区修改 | `git restore <file>` |
| 取消暂存 | `git restore --staged <file>` |
| 回退提交 | `git reset` |
| 反向提交 | `git revert` |

---

## 🔙 撤销工作区修改

```bash
# 撤销单个文件的修改
git restore <file>

# 撤销所有文件的修改
git restore .

# 传统方式
git checkout -- <file>
```

> ⚠️ **警告**：会丢失工作区修改，无法恢复！

---

## 📤 撤销暂存区

```bash
# 从暂存区移除（保留工作区修改）
git restore --staged <file>

# 传统方式
git reset HEAD <file>
```

---

## ⏪ git reset - 回退提交

### 三种模式

| 模式 | 版本库 | 暂存区 | 工作区 |
|------|--------|--------|--------|
| `--soft` | ✓回退 | 保留 | 保留 |
| `--mixed`（默认） | ✓回退 | ✓清空 | 保留 |
| `--hard` | ✓回退 | ✓清空 | ✓清空 |

```bash
# 回退到上一个提交，保留更改在暂存区
git reset --soft HEAD~1

# 回退到上一个提交，更改在工作区
git reset HEAD~1

# 完全回退，丢弃所有更改
git reset --hard HEAD~1
```

---

## ↩️ git revert - 反向提交

创建新提交来撤销更改，不改变历史：

```bash
git revert HEAD
git revert <commit-hash>
```

### reset vs revert

| 特性 | reset | revert |
|------|-------|--------|
| 历史 | 改写 | 保留 |
| 适用 | 本地提交 | 已推送的提交 |

---

## 🎯 常见场景

```bash
# 撤销文件修改
git restore <file>

# 取消暂存
git restore --staged <file>

# 撤销刚才的提交
git reset --soft HEAD~1

# 撤销已推送的提交
git revert <commit-hash>
```

---

## 📝 本章小结

| 命令 | 作用 |
|------|------|
| `git restore <file>` | 撤销工作区修改 |
| `git restore --staged <file>` | 取消暂存 |
| `git reset --soft HEAD~1` | 回退但保留更改 |
| `git reset --hard HEAD~1` | 完全回退 |
| `git revert <commit>` | 反向提交 |

---

## ➡️ 下一步

继续学习 [模块 3: 分支管理](../../3-branch-management/3.1-branch-basics/README.md)

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md) | [流程图](diagrams.md)
