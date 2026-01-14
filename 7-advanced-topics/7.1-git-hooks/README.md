# 7.1 Git Hooks

> 🎯 学习目标：理解 Git Hooks，编写自动化脚本

---

## 📚 什么是 Git Hooks？

Git 在特定操作时触发的脚本，位于 `.git/hooks/` 目录。

---

## 🔧 常用 Hooks

| Hook | 触发时机 |
|------|----------|
| `pre-commit` | 提交前 |
| `commit-msg` | 提交消息保存后 |
| `pre-push` | 推送前 |
| `post-merge` | 合并后 |

---

## 📝 示例：pre-commit

```bash
#!/bin/sh
# .git/hooks/pre-commit

# 运行测试
npm test
if [ $? -ne 0 ]; then
    echo "测试失败，禁止提交"
    exit 1
fi
```

---

## 💡 使用 Husky

```bash
npm install husky --save-dev
npx husky init
```

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
