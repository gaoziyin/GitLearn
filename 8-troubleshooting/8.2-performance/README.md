# 8.2 性能优化

> 🎯 学习目标：优化 Git 仓库性能

---

## 🔧 优化技巧

### 1. 垃圾回收

```bash
git gc
git gc --aggressive
```

### 2. 清理不需要的文件

```bash
git clean -fd
```

### 3. 浅克隆

```bash
# 只克隆最近 1 次提交
git clone --depth 1 <url>
```

### 4. 稀疏检出

```bash
git sparse-checkout init
git sparse-checkout set <path>
```

### 5. 查看仓库大小

```bash
git count-objects -vH
```

---

## 📝 瘦身技巧

| 场景 | 命令 |
|------|------|
| 垃圾回收 | `git gc` |
| 浅克隆 | `git clone --depth 1` |
| 清理未跟踪文件 | `git clean -fd` |

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
