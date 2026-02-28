# GitDiagram Prompt 工程架构

> 基于 `prompts.py` 的三阶段 Prompt 流水线设计

---

## 📐 整体架构

```mermaid
flowchart TD
    subgraph Input["📥 输入层"]
        A["📁 File Tree\n完整项目文件树"] 
        B["📄 README.md\n项目说明文档"]
    end
    
    subgraph Stage1["🔍 Stage 1: 分析理解"]
        P1["SYSTEM_FIRST_PROMPT\n系统解释生成"]
        C["🎯 详细系统设计说明\n<system_explanation>"]
    end
    
    subgraph Stage2["🗺️ Stage 2: 映射关联"]
        P2["SYSTEM_SECOND_PROMPT\n文件路径映射"]
        D["📍 组件-文件映射\n<component_mapping>"]
    end
    
    subgraph Stage3["🎨 Stage 3: 代码生成"]
        P3["SYSTEM_THIRD_PROMPT\nMermaid.js 生成"]
        E["📊 Mermaid.js 图表代码"]
    end
    
    subgraph Fix["🔧 语法修复"]
        F["SYSTEM_FIX_MERMAID_Prompt\n语法校验修复"]
    end
    
    subgraph Output["📤 输出"]
        G["🎉 可交互架构图\n(支持点击跳转)"]
    end
    
    A --> P1
    B --> P1
    P1 --> C
    C --> P2
    P2 --> D
    C --> P3
    D --> P3
    P3 --> E
    E --> F
    F --> G
    
    classDef input fill:#e1f5fe,stroke:#01579b
    classDef process fill:#fff3e0,stroke:#e65100
    classDef output fill:#e8f5e9,stroke:#1b5e20
    
    class A,B input
    class P1,P2,P3,F process
    class C,D,E,G output
```

---

## 🔄 Prompt 流水线详解

### Stage 1: 系统分析 (SYSTEM_FIRST_PROMPT)

```mermaid
flowchart LR
    subgraph Input
        F["📁 File Tree"] 
        R["📄 README"]
    end
    
    subgraph Prompt1["分析任务"]
        T1["1. 识别项目类型\n& 目的"]
        T2["2. 分析目录结构"]
        T3["3. 提取技术栈"]
        T4["4. 确定组件关系"]
    end
    
    subgraph Output
        O["🎯 详细系统设计说明"]
    end
    
    F --> T1
    R --> T1
    T1 --> T2
    T2 --> T3
    T3 --> T4
    T4 --> O
```

**核心任务:**
- 识别项目类型 (全栈/开源工具/编译器等)
- 分析目录结构模式 (MVC/微服务等)
- 提取关键框架和库
- 确定组件间关系

---

### Stage 2: 路径映射 (SYSTEM_SECOND_PROMPT)

```mermaid
flowchart LR
    subgraph Input
        E["📝 系统设计说明"]
        F["📁 文件树"]
    end
    
    subgraph Prompt2["映射任务"]
        M1["识别关键组件"]
        M2["匹配文件路径"]
        M3["过滤无效映射"]
    end
    
    Output["📍 组件→文件映射"]
    
    E --> M1
    F --> M1
    M1 --> M2
    M2 --> M3
    M3 --> Output
```

**核心任务:**
- 将组件映射到具体文件/目录
- 为图表添加交互性
- 只保留明确匹配的路径

---

### Stage 3: Mermaid 生成 (SYSTEM_THIRD_PROMPT)

```mermaid
flowchart TD
    subgraph Input
        E["📝 系统设计说明"]
        M["📍 组件映射"]
    end
    
    subgraph Rules["生成规则"]
        R1["垂直布局优先"]
        R2["添加颜色样式"]
        R3["包含点击事件"]
        R4["处理特殊字符"]
    end
    
    Output["📊 Mermaid 代码"]
    
    E --> R1
    M --> R1
    R1 --> R2
    R2 --> R3
    R3 --> R4
    R4 --> Output
```

**关键约束:**
- 🔴 避免水平长列表，垂直布局
- 🎨 必须添加颜色
- 🔗 添加 click 事件链接到源文件
- ⚠️ 特殊字符需用引号包裹

---

## 🎯 设计亮点

### 1. 成本优化策略

| 策略 | 说明 |
|------|------|
| 不包含完整文件内容 | 仅用文件树 + README |
| Token 节省 | vs 包含全部文件内容: ~5x 节省 |
| 可能的付费功能 | 完整文件内容分析 |

### 2. 精度优化 (Prompt 分离)

```mermaid
flowchart LR
    subgraph Before["❌ 之前 (单一Prompt)"]
        A["解释 + 映射 + 生成"]
    end
    
    subgraph After["✅ 现在 (三阶段)"]
        B["分析 → 映射 → 生成"]
    end
    
    A -->|"精度下降"| C["丢失细节"]
    B -->|"精度提升"| D["专注各阶段"]
```

**原因**: 原来让 Claude 同时做解释+映射+生成时，映射会抢占解释的"精力"，导致细节丢失。

### 3. 交互性支持

```mermaid
flowchart TD
    subgraph Node["图表节点"]
        N["Backend Service"]
    end
    
    subgraph ClickEvent["点击事件"]
        C["click N \"backend/app/api.py\""]
    end
    
    subgraph Result["用户点击"]
        R["🔗 跳转到 GitHub 源文件"]
    end
    
    N --> C --> R
```

---

## 📋 Mermaid 语法约束总结

| 规则 | ❌ 错误 | ✅ 正确 |
|------|--------|--------|
| 特殊字符 | `EX[/api/process]:::api` | `EX["/api/process"]:::api` |
| 子图样式 | `subgraph "A":::foo` | 在节点上应用样式 |
| 关系标签空格 | `A -->| "label" | B` | `A -->|"label"| B` |
| 子图别名 | `subgraph A "Layer A"` | `subgraph "Layer A"` |

---

## 🔧 修复 Prompt (SYSTEM_FIX_MERMAID_PROMPT)

```mermaid
flowchart TD
    subgraph Input
        E["❌ 有语法错误的\nMermaid 代码"]
    end
    
    subgraph Task["修复任务"]
        F1["修复引号问题"]
        F2["修复子图样式"]
        F3["修复空格问题"]
        F4["保留点击事件"]
    end
    
    Output["✅ 修复后的\nMermaid 代码"]
    
    E --> F1
    F1 --> F2
    F2 --> F3
    F3 --> F4
    F4 --> Output
```

---

## 📊 总体流程图

```mermaid
sequenceDiagram
    participant User as 用户
    participant P1 as Stage 1
    participant P2 as Stage 2
    participant P3 as Stage 3
    participant Fix as 语法修复
    participant UI as 前端渲染

    User->>P1: 提交 Repository<br/>(File Tree + README)
    P1-->>P1: 分析项目结构<br/>技术栈/组件关系
    P1->>P2: 返回系统设计说明
    
    P2-->>P2: 映射组件到<br/>文件/目录路径
    P2->>P3: 返回组件映射
    
    P3-->>P3: 生成 Mermaid 代码<br/>添加颜色/点击事件
    P3->>Fix: 语法检查修复
    
    Fix->>UI: 返回有效 Mermaid
    UI-->>User: 渲染可交互图表
```

---

## 💡 设计原则总结

| 原则 | 应用 |
|------|------|
| **单一职责** | 每个 Prompt 只做一件事 |
| **渐进式详情** | 从分析→映射→生成，层层递进 |
| **成本意识** | 用文件树代替完整内容 |
| **交互优先** | 点击跳转提升用户体验 |
| **垂直布局** | 适应不同屏幕宽度 |
| **语法保障** | 专门的修复 Prompt |

---

*分析完成时间: 2026-02-28*
