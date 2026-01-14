# 2.1 流程图：文件追踪与提交

---

## 📊 基本提交流程

```mermaid
flowchart LR
    A["📄 编辑文件"] --> B["git status"]
    B --> C["git add"]
    C --> D["git status"]
    D --> E["git commit"]
    E --> F["✓ 完成"]
    
    style A fill:#e3f2fd
    style C fill:#fff3e0
    style E fill:#c8e6c9
```

---

## 🔄 文件状态流转

```mermaid
stateDiagram-v2
    [*] --> Untracked: 创建新文件
    Untracked --> Staged: git add
    Staged --> Committed: git commit
    Committed --> Modified: 编辑文件
    Modified --> Staged: git add
    Modified --> Committed: git checkout
    Staged --> Untracked: git rm --cached
```

---

## 📋 git status 输出解读

```mermaid
graph TD
    STATUS["git status 输出"]
    
    STATUS --> GREEN["🟢 绿色区域<br/>Changes to be committed"]
    STATUS --> RED1["🔴 红色区域 1<br/>Changes not staged"]
    STATUS --> RED2["🔴 红色区域 2<br/>Untracked files"]
    
    GREEN --> G1["已暂存的更改<br/>等待 commit"]
    RED1 --> R1["已跟踪但已修改<br/>需要 git add"]
    RED2 --> R2["新创建的文件<br/>需要 git add"]
    
    style GREEN fill:#c8e6c9
    style RED1 fill:#ffcdd2
    style RED2 fill:#ffcdd2
```

---

## ➕ git add 选项对比

```mermaid
graph TB
    subgraph "git add 选项"
        A1["git add ."]
        A2["git add -A"]
        A3["git add -u"]
    end
    
    subgraph "效果"
        E1["✓ 新文件<br/>✓ 修改<br/>✓ 删除"]
        E2["✓ 新文件<br/>✓ 修改<br/>✓ 删除"]
        E3["✗ 新文件<br/>✓ 修改<br/>✓ 删除"]
    end
    
    A1 --> E1
    A2 --> E2
    A3 --> E3
    
    style E1 fill:#c8e6c9
    style E2 fill:#c8e6c9
    style E3 fill:#fff3e0
```

---

## 📝 提交消息规范

```mermaid
graph LR
    subgraph "提交类型"
        T1["feat: 新功能"]
        T2["fix: 修复bug"]
        T3["docs: 文档"]
        T4["style: 格式"]
        T5["refactor: 重构"]
    end
```

---

## 🚫 .gitignore 匹配规则

```mermaid
flowchart TD
    FILE["新文件"]
    FILE --> CHECK{"检查 .gitignore"}
    
    CHECK -->|"匹配规则"| IGNORE["✗ 被忽略<br/>不会被追踪"]
    CHECK -->|"不匹配"| TRACK["✓ 正常追踪"]
    CHECK -->|"匹配但有 !"| TRACK
    
    style IGNORE fill:#ffcdd2
    style TRACK fill:#c8e6c9
```

---

## 📂 .gitignore 语法

```mermaid
graph TD
    subgraph "忽略规则语法"
        R1["*.log → 忽略所有.log文件"]
        R2["dir/ → 忽略整个目录"]
        R3["!file → 取反，不忽略"]
        R4["/path → 仅根目录匹配"]
        R5["** → 匹配任意目录"]
    end
```

---

## 🔧 git commit --amend

```mermaid
flowchart LR
    subgraph "修改最后提交"
        C1["提交 A<br/>（遗漏文件）"]
        FIX["git add 遗漏文件<br/>git commit --amend"]
        C2["提交 A'<br/>（包含遗漏文件）"]
    end
    
    C1 --> FIX --> C2
    
    style C1 fill:#ffcdd2
    style C2 fill:#c8e6c9
```

---

## 📸 暂存区快照机制

```mermaid
sequenceDiagram
    participant WD as 工作区
    participant SA as 暂存区
    participant REPO as 版本库
    
    Note over WD: file.txt = "v1"
    WD->>SA: git add file.txt
    Note over SA: 保存 "v1" 快照
    
    Note over WD: file.txt = "v2"
    Note over SA: 仍是 "v1"
    
    SA->>REPO: git commit
    Note over REPO: 提交的是 "v1"
```

---

## 🎯 完整工作流

```mermaid
flowchart TD
    START[开始工作] --> EDIT[编辑代码文件]
    EDIT --> STATUS1[git status<br/>查看状态]
    STATUS1 --> ADD[git add<br/>暂存更改]
    ADD --> STATUS2[git status<br/>确认暂存]
    STATUS2 --> COMMIT[git commit -m<br/>提交更改]
    COMMIT --> DONE[完成 ✓]
    
    COMMIT --> OOPS{发现问题?}
    OOPS -->|遗漏文件| AMEND[git commit --amend]
    AMEND --> DONE
    
    style START fill:#e3f2fd
    style DONE fill:#c8e6c9
```

---

> 📖 [返回教程](README.md) | [查看练习](exercises.md)
