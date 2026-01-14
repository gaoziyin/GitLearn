# 3.2 流程图：分支合并

---

## 📊 Fast-forward vs 三方合并

```mermaid
graph LR
    subgraph "Fast-forward"
        FF1["main: C1-C2"]
        FF2["feature: C1-C2-F1-F2"]
        FF3["合并后 main: C1-C2-F1-F2"]
        FF1 --> FF3
        FF2 --> FF3
    end
```

```mermaid
graph LR
    subgraph "三方合并"
        TW1["main: C1-C2-C3"]
        TW2["feature: C1-C2-F1"]
        TW3["合并后: C1-C2-C3-F1-M"]
        TW1 --> TW3
        TW2 --> TW3
    end
```

---

## 🔀 合并流程

```mermaid
flowchart TD
    A["切换到目标分支<br/>git switch main"]
    B["执行合并<br/>git merge feature"]
    C{"有冲突?"}
    D["解决冲突"]
    E["完成合并"]
    
    A --> B --> C
    C -->|是| D --> E
    C -->|否| E
```

---

> 📖 [返回教程](README.md) | [练习题](exercises.md)
