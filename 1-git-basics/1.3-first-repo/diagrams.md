# 1.3 流程图：创建第一个仓库

---

## 📊 获取仓库的两种方式

```mermaid
flowchart TD
    A[🎯 需要 Git 仓库] --> B{项目情况}
    
    B -->|新项目| C["git init"]
    B -->|已有项目| D["git clone"]
    
    C --> E["在当前目录创建 .git"]
    D --> F["从远程复制完整仓库"]
    
    E --> G[继续创建项目文件]
    F --> H[开始参与开发]
    
    style C fill:#e3f2fd
    style D fill:#e8f5e9
```

---

## 🆕 git init 流程

```mermaid
flowchart LR
    subgraph "执行前"
        A1["📁 空目录<br/>my-project/"]
    end
    
    subgraph "执行 git init"
        B1[("⚙️ 初始化")]
    end
    
    subgraph "执行后"
        C1["📁 my-project/<br/>└── 📁 .git/"]
    end
    
    A1 --> B1 --> C1
```

---

## 📥 git clone 流程

```mermaid
flowchart TB
    A["☁️ 远程仓库<br/>github.com/user/repo"] --> B["git clone URL"]
    B --> C["📁 本地仓库<br/>repo/"]
    
    C --> D["✓ 完整代码"]
    C --> E["✓ 全部历史"]
    C --> F["✓ 远程配置"]
    
    style A fill:#e3f2fd
    style C fill:#c8e6c9
```

---

## 📂 .git 目录结构

```mermaid
graph TD
    GIT[".git/"] --> HEAD["📄 HEAD<br/>当前分支指针"]
    GIT --> CONFIG["📄 config<br/>仓库配置"]
    GIT --> OBJECTS["📁 objects/<br/>对象数据库"]
    GIT --> REFS["📁 refs/<br/>引用目录"]
    GIT --> HOOKS["📁 hooks/<br/>钩子脚本"]
    
    REFS --> HEADS["📁 heads/<br/>分支"]
    REFS --> TAGS["📁 tags/<br/>标签"]
    
    style GIT fill:#fff3e0
    style HEAD fill:#e3f2fd
    style CONFIG fill:#e3f2fd
    style OBJECTS fill:#e8f5e9
    style REFS fill:#e8f5e9
```

---

## 🔄 init vs clone 对比

```mermaid
graph TB
    subgraph "git init"
        I1["空白仓库"] --> I2["无历史记录"]
        I2 --> I3["无远程配置"]
        I3 --> I4["从零开始"]
    end
    
    subgraph "git clone"
        C1["完整复制"] --> C2["包含历史"]
        C2 --> C3["自动配置 origin"]
        C3 --> C4["立即可用"]
    end
```

---

## 📋 完整初始化流程

```mermaid
flowchart TD
    A[开始] --> B["mkdir project<br/>创建目录"]
    B --> C["cd project<br/>进入目录"]
    C --> D["git init<br/>初始化仓库"]
    D --> E["创建文件<br/>README.md, .gitignore"]
    E --> F["git add .<br/>添加所有文件"]
    F --> G["git commit<br/>首次提交"]
    G --> H[完成 ✓]
    
    style A fill:#e3f2fd
    style H fill:#c8e6c9
    style D fill:#fff3e0
    style G fill:#fff3e0
```

---

## ⚠️ 注意事项

```mermaid
graph TD
    subgraph "❌ 错误做法"
        E1["仓库内嵌套 git init"]
        E2["删除 .git 目录"]
    end
    
    subgraph "✓ 正确做法"
        R1["一个项目一个 .git"]
        R2["妥善保管 .git 目录"]
    end
    
    style E1 fill:#ffcdd2
    style E2 fill:#ffcdd2
    style R1 fill:#c8e6c9
    style R2 fill:#c8e6c9
```

---

## 🗄️ 普通仓库 vs 裸仓库

```mermaid
graph TB
    subgraph "普通仓库 (Normal)"
        N1["📁 project/<br/>├── 📄 files<br/>└── 📁 .git/"]
        N2["有工作区"]
        N3["可以编辑文件"]
        N4["开发者使用"]
    end
    
    subgraph "裸仓库 (Bare)"
        B1["📁 project.git/<br/>├── HEAD<br/>├── objects/<br/>└── refs/"]
        B2["无工作区"]
        B3["只存储版本数据"]
        B4["服务器使用"]
    end
```

---

## 🌐 克隆协议对比

```mermaid
graph LR
    subgraph "HTTPS"
        H1["https://github.com/..."]
        H2["✓ 无需配置"]
        H3["每次输入密码"]
    end
    
    subgraph "SSH"
        S1["git@github.com:..."]
        S2["需要 SSH Key"]
        S3["✓ 免密操作"]
    end
    
    style H1 fill:#e3f2fd
    style S1 fill:#e8f5e9
```

---

> 📖 [返回教程](README.md) | [查看练习](exercises.md)
