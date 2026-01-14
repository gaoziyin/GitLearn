# 1.1 流程图：Git 简介与安装

---

## 📊 版本控制系统对比

```mermaid
graph TB
    subgraph "集中式版本控制 (CVCS)"
        direction TB
        CS[("🖥️ 中央服务器<br/>存储所有版本")]
        D1["💻 开发者 1<br/>只有当前版本"]
        D2["💻 开发者 2<br/>只有当前版本"]
        D3["💻 开发者 3<br/>只有当前版本"]
        
        CS <--> D1
        CS <--> D2
        CS <--> D3
    end
```

```mermaid
graph TB
    subgraph "分布式版本控制 (DVCS)"
        direction TB
        RS[("☁️ 远程服务器<br/>完整仓库")]
        G1["💻 开发者 1<br/>完整仓库"]
        G2["💻 开发者 2<br/>完整仓库"]
        G3["💻 开发者 3<br/>完整仓库"]
        
        RS <--> G1
        RS <--> G2
        RS <--> G3
        G1 <-.-> G2
        G2 <-.-> G3
        G1 <-.-> G3
    end
```

---

## 🔧 Git 安装流程

```mermaid
flowchart TD
    A[开始安装 Git] --> B{选择操作系统}
    
    B -->|Windows| W1[访问 git-scm.com]
    W1 --> W2[下载 Windows 安装包]
    W2 --> W3[运行安装程序]
    W3 --> W4[使用默认配置安装]
    
    B -->|macOS| M1{选择安装方式}
    M1 -->|Homebrew| M2[brew install git]
    M1 -->|Xcode| M3[xcode-select --install]
    
    B -->|Linux| L1{选择发行版}
    L1 -->|Ubuntu/Debian| L2[apt install git]
    L1 -->|CentOS/RHEL| L3[yum install git]
    L1 -->|Fedora| L4[dnf install git]
    
    W4 --> V[验证安装<br/>git --version]
    M2 --> V
    M3 --> V
    L2 --> V
    L3 --> V
    L4 --> V
    
    V --> C[配置用户信息]
    C --> D[完成 ✓]

    style A fill:#e3f2fd
    style D fill:#c8e6c9
    style V fill:#fff3e0
```

---

## ⚙️ Git 配置层级

```mermaid
graph TB
    subgraph "配置优先级（从高到低）"
        direction TB
        L["📁 Local (仓库级)<br/>.git/config<br/>仅当前项目生效"]
        G["👤 Global (用户级)<br/>~/.gitconfig<br/>当前用户所有项目"]
        S["🖥️ System (系统级)<br/>/etc/gitconfig<br/>所有用户所有项目"]
        
        L --> G --> S
    end
    
    style L fill:#c8e6c9
    style G fill:#fff3e0
    style S fill:#e3f2fd
```

---

## 📋 初始配置流程

```mermaid
flowchart LR
    A[安装完成] --> B[设置用户名]
    B --> C[设置邮箱]
    C --> D{可选配置}
    
    D --> E[设置编辑器]
    D --> F[设置默认分支名]
    D --> G[设置颜色输出]
    D --> H[设置换行符处理]
    
    E --> I[配置完成]
    F --> I
    G --> I
    H --> I
    
    I --> J[验证配置<br/>git config --list]

    style A fill:#e3f2fd
    style I fill:#c8e6c9
    style J fill:#fff3e0
```

---

## 🔄 为什么需要版本控制

```mermaid
mindmap
  root((版本控制<br/>的价值))
    历史追踪
      记录每次修改
      查看变更内容
      了解修改原因
    版本回退
      恢复历史版本
      撤销错误修改
      对比不同版本
    团队协作
      多人同时开发
      合并代码更改
      解决代码冲突
    分支管理
      隔离开发功能
      实验性开发
      并行开发
    备份安全
      分布式存储
      多处备份
      防止数据丢失
```

---

## 📝 Git vs 传统备份

```mermaid
graph LR
    subgraph "传统备份方式 😱"
        T1[项目_v1.zip]
        T2[项目_v2.zip]
        T3[项目_final.zip]
        T4[项目_final_真的.zip]
        T5[项目_final_最终版.zip]
    end
    
    subgraph "Git 方式 ✨"
        G1[项目文件夹]
        G2[(.git 目录)]
        G1 --- G2
    end
```

---

> 📖 [返回教程](README.md) | [查看练习](exercises.md)
