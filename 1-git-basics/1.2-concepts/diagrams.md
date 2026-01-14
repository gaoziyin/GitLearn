# 1.2 流程图：Git 基本概念

---

## 📊 三个区域关系图

```mermaid
graph LR
    subgraph "你的项目文件夹"
        WD["📂 工作区<br/>Working Directory<br/>────────────<br/>你编辑的文件"]
        SA["📋 暂存区<br/>Staging Area<br/>────────────<br/>准备提交的更改"]
        REPO["🗄️ 版本库<br/>Repository (.git)<br/>────────────<br/>所有历史版本"]
    end
    
    WD -->|"git add"| SA
    SA -->|"git commit"| REPO
    REPO -->|"git checkout"| WD
    
    style WD fill:#e3f2fd
    style SA fill:#fff3e0
    style REPO fill:#e8f5e9
```

---

## 🔄 文件状态转换图

```mermaid
stateDiagram-v2
    [*] --> Untracked: 创建新文件
    Untracked --> Staged: git add
    Staged --> Committed: git commit
    Committed --> Modified: 编辑文件
    Modified --> Staged: git add
    Staged --> Modified: 继续编辑
    Modified --> Committed: git checkout
    
    note right of Untracked: 新文件<br/>Git 未跟踪
    note right of Staged: 已添加到暂存区<br/>等待提交
    note right of Committed: 已保存到版本库<br/>安全存储
    note right of Modified: 已修改<br/>未添加到暂存区
```

---

## 📋 完整工作流程

```mermaid
flowchart TB
    subgraph WD["工作区 Working Directory"]
        W1["📄 新建/修改文件"]
    end
    
    subgraph SA["暂存区 Staging Area"]
        S1["📋 暂存的更改快照"]
    end
    
    subgraph REPO["版本库 Repository"]
        R1["📚 提交历史"]
        R2["🔖 HEAD 指针"]
    end
    
    W1 -->|"① git add"| S1
    S1 -->|"② git commit"| R1
    R1 --> R2
    R2 -->|"③ git checkout"| W1
    
    style WD fill:#e3f2fd
    style SA fill:#fff3e0
    style REPO fill:#e8f5e9
```

---

## 🎯 状态颜色对应

```mermaid
graph TD
    subgraph "git status 输出颜色"
        U["🔴 红色<br/>未跟踪/已修改<br/>Untracked/Modified"]
        S["🟢 绿色<br/>已暂存<br/>Staged"]
        C["⚪ 无显示<br/>已提交/干净<br/>Committed/Clean"]
    end
    
    U -->|"git add"| S
    S -->|"git commit"| C
    C -->|"修改文件"| U
```

---

## 📁 Git 对象模型

```mermaid
graph TB
    subgraph "Git 对象类型"
        C1["📝 Commit 对象<br/>提交信息<br/>作者、时间、消息"]
        T1["📁 Tree 对象<br/>目录结构<br/>指向 blob 和子 tree"]
        B1["📄 Blob 对象<br/>文件内容<br/>纯二进制数据"]
        B2["📄 Blob 对象"]
        B3["📄 Blob 对象"]
    end
    
    C1 --> T1
    T1 --> B1
    T1 --> B2
    T1 --> B3
    
    style C1 fill:#e1bee7
    style T1 fill:#b2dfdb
    style B1 fill:#ffecb3
    style B2 fill:#ffecb3
    style B3 fill:#ffecb3
```

---

## 🔄 暂存区的作用

```mermaid
graph TB
    subgraph "为什么需要暂存区"
        A["场景：修改了 5 个文件"]
        B["需求：只提交其中 2 个"]
        
        A --> C{"有暂存区 ✓"}
        A --> D{"无暂存区 ✗"}
        
        C --> E["选择性暂存<br/>git add file1 file2"]
        E --> F["只提交选中的文件"]
        
        D --> G["必须全部提交<br/>或都不提交"]
    end
    
    style C fill:#c8e6c9
    style D fill:#ffcdd2
```

---

## 📚 提交历史示意

```mermaid
gitGraph
    commit id: "初始提交"
    commit id: "添加功能A"
    commit id: "修复Bug"
    commit id: "添加功能B"
    commit id: "当前状态" type: HIGHLIGHT
```

---

## 🎨 形象比喻：相机系统

```mermaid
graph LR
    subgraph "相机比喻"
        SCENE["📸 场景<br/>= 工作区<br/>你眼前的画面"]
        FRAMING["🖼️ 取景<br/>= git add<br/>选择要拍的内容"]
        VIEWFINDER["📋 取景框<br/>= 暂存区<br/>准备拍摄的画面"]
        SHUTTER["📷 快门<br/>= git commit<br/>按下保存"]
        ALBUM["📚 相册<br/>= 版本库<br/>永久保存的照片"]
    end
    
    SCENE --> FRAMING --> VIEWFINDER --> SHUTTER --> ALBUM
```

---

> 📖 [返回教程](README.md) | [查看练习](exercises.md)
