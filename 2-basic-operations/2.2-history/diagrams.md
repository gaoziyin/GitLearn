# 2.2 流程图：查看历史记录

---

## 📜 git log 格式选项

```mermaid
graph TD
    LOG["git log"]
    
    LOG --> DEFAULT["默认格式<br/>详细信息"]
    LOG --> ONELINE["--oneline<br/>单行显示"]
    LOG --> GRAPH["--graph<br/>图形化分支"]
    LOG --> STAT["--stat<br/>统计信息"]
    LOG --> P["-p<br/>显示差异"]
    
    ONELINE --> COMBO["常用组合<br/>git log --oneline --graph --all"]
    
    style LOG fill:#e3f2fd
    style COMBO fill:#c8e6c9
```

---

## 🔍 搜索过滤选项

```mermaid
flowchart TD
    subgraph "过滤条件"
        A["--author<br/>按作者"]
        B["--since/--until<br/>按时间"]
        C["--grep<br/>按消息"]
        D["-S<br/>按代码内容"]
        E["-- path<br/>按文件"]
    end
    
    LOG["git log"] --> A & B & C & D & E
```

---

## 📋 git show 功能

```mermaid
graph LR
    SHOW["git show"]
    
    SHOW --> HEAD["git show<br/>最新提交"]
    SHOW --> HASH["git show hash<br/>指定提交"]
    SHOW --> FILE["git show hash:file<br/>某版本的文件"]
    
    style SHOW fill:#e3f2fd
```

---

## 🔄 git diff 对比区域

```mermaid
graph TB
    subgraph "三个区域"
        WD["📂 工作区<br/>Working Directory"]
        SA["📋 暂存区<br/>Staging Area"]
        REPO["🗄️ 版本库<br/>Repository"]
    end
    
    WD <-->|"git diff"| SA
    SA <-->|"git diff --cached<br/>git diff --staged"| REPO
    WD <-->|"git diff HEAD"| REPO
    
    style WD fill:#e3f2fd
    style SA fill:#fff3e0
    style REPO fill:#c8e6c9
```

---

## 📊 diff 输出解读

```mermaid
graph TD
    DIFF["diff 输出结构"]
    
    DIFF --> HEADER["文件头<br/>diff --git a/file b/file"]
    DIFF --> INDEX["索引行<br/>index hash1..hash2"]
    DIFF --> FILES["文件标记<br/>--- a/file<br/>+++ b/file"]
    DIFF --> HUNK["块标记<br/>@@ -1,3 +1,4 @@"]
    DIFF --> CONTENT["内容<br/>空格=不变<br/>-=删除<br/>+=新增"]
    
    style HUNK fill:#fff3e0
    style CONTENT fill:#c8e6c9
```

---

## 📝 引用简写

```mermaid
graph LR
    HEAD["HEAD<br/>当前提交"] --> H1["HEAD~1<br/>HEAD^<br/>上一个"]
    H1 --> H2["HEAD~2<br/>上上个"]
    H2 --> H3["HEAD~n<br/>往前第n个"]
    
    style HEAD fill:#e3f2fd
```

---

## 🎯 常用场景

```mermaid
flowchart TD
    Q["我想要..."]
    
    Q --> Q1["查看提交历史"]
    Q --> Q2["看某次提交改了什么"]
    Q --> Q3["看当前改了什么"]
    Q --> Q4["看暂存了什么"]
    Q --> Q5["搜索某个改动"]
    
    Q1 --> A1["git log --oneline"]
    Q2 --> A2["git show hash"]
    Q3 --> A3["git diff"]
    Q4 --> A4["git diff --cached"]
    Q5 --> A5["git log -S'keyword'"]
    
    style Q fill:#e3f2fd
    style A1 fill:#c8e6c9
    style A2 fill:#c8e6c9
    style A3 fill:#c8e6c9
    style A4 fill:#c8e6c9
    style A5 fill:#c8e6c9
```

---

## 📈 提交历史可视化

```mermaid
gitGraph
    commit id: "c1" tag: "初始提交"
    commit id: "c2"
    branch feature
    checkout feature
    commit id: "f1"
    commit id: "f2"
    checkout main
    commit id: "c3"
    merge feature id: "merge"
    commit id: "c4" tag: "当前"
```

---

## 🔄 工作流程

```mermaid
flowchart LR
    A["编辑代码"]
    B["git diff<br/>查看更改"]
    C["git add<br/>暂存"]
    D["git diff --cached<br/>确认暂存"]
    E["git commit<br/>提交"]
    F["git log<br/>查看历史"]
    
    A --> B --> C --> D --> E --> F
    
    style B fill:#fff3e0
    style D fill:#fff3e0
    style F fill:#fff3e0
```

---

> 📖 [返回教程](README.md) | [查看练习](exercises.md)
