# 2.3 流程图：撤销与回退

---

## 📊 撤销决策流程

```mermaid
flowchart TD
    A[需要撤销] --> B{撤销什么?}
    B -->|工作区修改| C["git restore file"]
    B -->|暂存区| D["git restore --staged file"]
    B -->|已提交| E{是否已推送?}
    E -->|否| F["git reset"]
    E -->|是| G["git revert"]
```

---

## ⏪ reset 三种模式

```mermaid
graph TD
    subgraph "git reset 模式"
        SOFT["--soft<br/>版本库回退<br/>暂存区保留<br/>工作区保留"]
        MIXED["--mixed (默认)<br/>版本库回退<br/>暂存区清空<br/>工作区保留"]
        HARD["--hard<br/>版本库回退<br/>暂存区清空<br/>工作区清空"]
    end
    
    style SOFT fill:#c8e6c9
    style MIXED fill:#fff3e0
    style HARD fill:#ffcdd2
```

---

## 🔄 reset vs revert

```mermaid
graph LR
    subgraph "reset (改写历史)"
        R1["A-B-C-D"] -->|"reset"| R2["A-B-C"]
    end
    
    subgraph "revert (保留历史)"
        V1["A-B-C-D"] -->|"revert"| V2["A-B-C-D-D'"]
    end
```

---

> 📖 [返回教程](README.md) | [练习题](exercises.md)
