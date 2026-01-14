# 3.3 流程图：解决冲突

---

## 📊 冲突解决流程

```mermaid
flowchart TD
    A["git merge feature"] --> B{"产生冲突?"}
    B -->|否| C["合并完成 ✓"]
    B -->|是| D["查看冲突文件<br/>git status"]
    D --> E["手动编辑冲突文件<br/>删除标记，保留正确内容"]
    E --> F["git add 冲突文件"]
    F --> G["git commit"]
    G --> C
    
    B -->|放弃| H["git merge --abort"]
```

---

## 📋 冲突标记结构

```mermaid
graph TD
    A["<<<<<<< HEAD"] --> B["当前分支内容"]
    B --> C["======="]
    C --> D["合并分支内容"]
    D --> E[">>>>>>> feature"]
```

---

> 📖 [返回教程](README.md) | [练习题](exercises.md)
