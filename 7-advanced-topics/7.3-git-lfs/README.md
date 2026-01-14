# 7.3 Git LFS (大文件存储)

> 🎯 学习目标：使用 Git LFS 管理大文件

---

## 📚 什么是 Git LFS？

将大文件（图片、视频、二进制文件）存储在专门的服务器上。

---

## 🔧 安装和使用

```bash
# 安装
git lfs install

# 跟踪大文件
git lfs track "*.psd"
git lfs track "*.zip"

# 查看跟踪的文件类型
git lfs track

# 正常使用 Git
git add .
git commit -m "add large files"
git push
```

---

## 📋 .gitattributes

```
*.psd filter=lfs diff=lfs merge=lfs -text
*.zip filter=lfs diff=lfs merge=lfs -text
```

---

## 🎯 适用场景

- 设计素材（PSD、AI）
- 视频文件
- 编译后的二进制文件
- 数据集

---

> 📖 [返回目录](../../README.md) | [练习题](exercises.md)
