# GitDiagram 耦合点分析

> 基于 `prompts.py` 代码的耦合问题识别

---

## 📊 耦合点总览

```mermaid
flowchart TD
    subgraph Coupling["⚠️ 耦合区域"]
        C1["🔗 Prompt 硬编码"]
        C2["🔗 三阶段数据耦合"]
        C3["🔗 API 提供商耦合"]
        C4["🔗 前后端格式耦合"]
        C5["🔗 输入格式耦合"]
        C6["🔗 Mermaid 语法耦合"]
    end
    
    subgraph Impact["📈 影响"]
        I1["维护困难"]
        I2["扩展性差"]
        I3["测试困难"]
    end
    
    C1 --> I1
    C2 --> I2
    C3 --> I1
    C4 --> I2
    C5 --> I3
    C6 --> I1
```

---

## 🔴 1. Prompt 硬编码耦合

### 问题描述

```python
# ❌ 当前实现：所有 Prompt 硬编码在 Python 文件中
SYSTEM_FIRST_PROMPT = """..."""
SYSTEM_SECOND_PROMPT = """..."""
SYSTEM_THIRD_PROMPT = """..."""
SYSTEM_FIX_MERMAID_PROMPT = """..."""
```

### 影响

| 问题 | 说明 |
|------|------|
| **维护困难** | 修改 Prompt 需要改代码 |
| **版本控制不友好** | Prompt 变更无法独立追踪 |
| **多语言困难** | 难以实现 Prompt 国际化 |

### 建议解耦

```python
# ✅ 建议：外部化 Prompt 配置
# prompts/first_stage.yaml
SYSTEM_FIRST_PROMPT: |
  You are tasked with explaining...
  
# prompts/second_stage.yaml  
SYSTEM_SECOND_PROMPT: |
  You are tasked with mapping...

# 动态加载
def load_prompt(stage: str) -> str:
    return Path(f"prompts/{stage}.yaml").read_text()
```

---

## 🔴 2. 三阶段数据耦合

### 问题描述

Stage1 → Stage2 → Stage3 之间的数据传输依赖隐式格式：

```mermaid
sequenceDiagram
    participant S1 as Stage 1
    participant S2 as Stage 2
    participant S3 as Stage 3
    
    S1->>S2: <system_explanation>
    Note over S2: 隐式依赖特定<br/>格式的说明文本
    
    S1->>S3: <system_explanation>
    Note over S3: 隐式依赖相同<br/>格式的说明文本
    
    S2->>S3: <component_mapping>
    Note over S3: 隐式依赖特定<br/>格式的映射列表
```

### 隐式数据契约

| 阶段 | 依赖格式 | 风险 |
|------|----------|------|
| Stage 1 → 2 | `<system_explanation>` 标签 | 结构不稳定 |
| Stage 1 → 3 | 相同的 explanation | 重复传递 |
| Stage 2 → 3 | 编号列表格式 `1. Component: path` | 解析脆弱 |

### 建议解耦

```python
# ✅ 建议：显式数据结构 + 序列化
from dataclasses import dataclass
from typing import List

@dataclass
class SystemExplanation:
    project_type: str
    components: List[str]
    relationships: List[str]
    technologies: List[str]
    architecture_pattern: str

@dataclass
class ComponentMapping:
    component_name: str
    file_path: str
    is_directory: bool

# 阶段间传递结构化数据
def stage1(file_tree: str, readme: str) -> SystemExplanation:
    # ...
    
def stage2(explanation: SystemExplanation, file_tree: str) -> List[ComponentMapping]:
    # ...
```

---

## 🔴 3. API 提供商耦合

### 问题描述

代码直接耦合 Anthropic Claude API：

```python
# 从 prompts.py 注释可见
# "I will immediately put out there that I'm trying to reduce costs."
# "to include most file content... which would make for perfect diagrams, 
#  but thats too many tokens for my wallet"
# "Claude 3.5 Sonnet"
```

### 风险

| 问题 | 说明 |
|------|------|
| **供应商锁定** | 无法切换到 GPT-4 / Gemini |
| **定价变化脆弱** | Token 成本直接影响功能 |
| **模型版本依赖** | 特定于 Claude 3.5 Sonnet 能力 |

### 建议解耦

```python
# ✅ 建议：抽象 LLM Provider 接口
from abc import ABC, abstractmethod

class LLMProvider(ABC):
    @abstractmethod
    def generate(self, prompt: str, **kwargs) -> str:
        pass

class ClaudeProvider(LLMProvider):
    def __init__(self, api_key: str):
        self.client = Anthropic(api_key=api_key)
        
class OpenAIProvider(LLMProvider):
    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)

# 配置文件
# config.yaml
llm:
  provider: claude  # or openai, gemini
  model: claude-3-5-sonnet-20241022
```

---

## 🔴 4. 前后端格式耦合

### 问题描述

Stage 3 生成的 Mermaid 代码与前端渲染强耦合：

```python
# prompts.py 中的硬编码要求
"""
IMPORTANT!!: Please orient and draw the diagram as vertically as possible.
You must avoid long horizontal lists of nodes and sections!
You must include click events for components...
Do not try to include the full url. This will be processed by another program afterwards.
"""
```

### 耦合点

```mermaid
flowchart LR
    subgraph Backend["后端 (prompts.py)"]
        B["生成 Mermaid<br/>硬编码格式要求"]
    end
    
    subgraph Contract["📋 隐式契约"]
        C["click 事件格式<br/>垂直布局要求<br/>颜色样式"]
    end
    
    subgraph Frontend["前端"]
        F["必须解析相同<br/>格式的 Mermaid"]
    end
    
    B --> C --> F
```

### 建议解耦

```python
# ✅ 建议：定义显式 JSON 格式 + 独立渲染器
# 方案1: 返回结构化 JSON
{
    "diagram": {
        "type": "flowchart",
        "direction": "TD",
        "nodes": [
            {"id": "api", "label": "API", "style": "frontend", "click": "app/api.py"}
        ],
        "edges": [
            {"from": "api", "to": "db", "label": "reads"}
        ]
    }
}

# 方案2: 前端配置驱动的 Mermaid
# mermaid.config.js
const config = {
    direction: 'TD',
    theme: 'default',
    clickFormat: 'relative'  // 或 'full-url'
}
```

---

## 🟡 5. 输入格式耦合

### 问题描述

```python
# 当前输入格式固定
# 1. The complete and entire file tree 
# 2. The README file
```

### 风险

| 问题 | 说明 |
|------|------|
| **无法扩展输入** | 难以添加 package.json, requirements.txt |
| **文件大小限制** | 大型仓库可能超出 token 限制 |
| **选择性提取困难** | 无法只分析特定模块 |

### 建议解耦

```python
# ✅ 建议：可配置输入源
class RepositoryInput:
    def __init__(self):
        self.sources: Dict[str, str] = {}
        
    def add_source(self, name: str, content: str):
        self.sources[name] = content
        
# 配置化
# input_config.yaml
sources:
  - type: file_tree
    enabled: true
  - type: readme
    enabled: true
  - type: package_json
    enabled: false
  - type: requirements
    enabled: false
```

---

## 🟡 6. Mermaid 语法约束耦合

### 问题描述

Stage 3 包含了大量 Mermaid 语法细节：

```python
"""
EXTREMELY Important notes on syntax!!! (PAY ATTENTION TO THIS):
- Make sure to add colour to the diagram!!!
- In Mermaid.js syntax, we cannot include special characters...
- In Mermaid.js syntax, you cannot apply a class style directly within...
- In Mermaid.js syntax, there cannot be spaces in the relationship label...
- In Mermaid.js syntax, you cannot give subgraphs an alias like nodes.
"""
```

### 风险

- Prompt 膨胀，核心指令被稀释
- Mermaid 版本升级可能导致不兼容
- 语法修复 Prompt 暴露了生成质量不稳定

### 建议解耦

```python
# ✅ 建议：独立的语法验证服务
class MermaidValidator:
    def __init__(self, rules: List[SyntaxRule]):
        self.rules = rules
        
    def validate(self, code: str) -> ValidationResult:
        # 独立的语法检查逻辑
        pass
        
    def fix(self, code: str) -> str:
        # 独立的修复逻辑
        pass

# 分离关注点
# 1. 语义生成 Prompt (只关注图表语义)
# 2. 语法验证器 (处理技术细节)
```

---

## 📈 耦合度评估矩阵

| 耦合类型 | 严重程度 | 可测试性 | 改造成本 |
|----------|----------|----------|----------|
| Prompt 硬编码 | 🔴 高 | ⚠️ 差 | 💰 中 |
| 三阶段数据 | 🔴 高 | ⚠️ 差 | 💰💰 高 |
| API 提供商 | 🟡 中 | ✅ 好 | 💰 低 |
| 前后端格式 | 🟡 中 | ⚠️ 差 | 💰💰 高 |
| 输入格式 | 🟢 低 | ✅ 好 | 💰 低 |
| Mermaid 语法 | 🟡 中 | ✅ 好 | 💰 中 |

---

## 🎯 推荐解耦优先级

```mermaid
flowchart LR
    P1["1. 抽象 LLM Provider<br/>最快见效"] --> P2
    P2["2. 外部化 Prompts<br/>提升可维护性"] --> P3
    P3["3. 结构化数据传递<br/>提升稳定性"] --> P4
    P4["4. 独立语法验证器<br/>提升生成质量"]
    
    style P1 fill:#c8e6c9
    style P2 fill:#fff9c4
    style P3 fill:#ffccbc
    style P4 fill:#ffcdd2
```

---

## 📝 总结

| 耦合点 | 建议方案 |
|--------|----------|
| Prompt 硬编码 | YAML/JSON 配置外部化 |
| 三阶段数据 | dataclass + 显式序列化 |
| API 提供商 | 抽象 Provider 接口 |
| 前后端格式 | 结构化 JSON + 配置驱动 |
| 输入格式 | 配置化输入源 |
| Mermaid 语法 | 独立验证器服务 |

---

*分析时间: 2026-02-28*
