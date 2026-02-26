# 🤖 AI 学习知识库

> 涵盖 MCP、Skill、AI Agent、OpenClaw 等前沿技术
> 
> 长期更新，欢迎贡献！

---

## 📚 目录

- [AI Agent（智能代理）](#ai-agent智能代理)
  - [什么是 AI Agent？](#什么是-ai-agent)
  - [核心能力详解](#核心能力详解)
  - [Agent 架构深度解析](#agent-架构深度解析)
  - [主流 Agent 框架对比](#主流-agent-框架对比)
  - [Agent 类型详解](#agent-类型详解)
  - [实战 Prompt 模板](#实战-prompt-模板)
- [MCP（模型上下文协议）](#mcp模型上下文协议)
  - [什么是 MCP？](#什么是-mcp)
  - [MCP 协议详解](#mcp-协议详解)
  - [MCP Server 开发](#mcp-server-开发)
  - [与 Tool Calling 对比](#与-tool-calling-对比)
  - [MCP 生态资源](#mcp-生态资源)
- [Skill（技能系统）](#skill技能系统)
  - [什么是 Skill？](#什么是-skill)
  - [Skill 结构详解](#skill-结构详解)
  - [SKILL.md 完整字段](#skillmd-完整字段)
  - [Skill 设计模式](#skill-设计模式)
  - [Skill 开发实战](#skill-开发实战)
- [OpenClaw 框架](#openclaw-框架)
  - [什么是 OpenClaw？](#什么是-openclaw)
  - [核心特性详解](#核心特性详解)
  - [架构深度解析](#架构深度解析)
  - [核心概念详解](#核心概念详解)
  - [文件结构详解](#文件结构详解)
  - [常用命令详解](#常用命令详解)
- [相关工具与资源](#相关工具与资源)
  - [开发工具](#开发工具)
  - [必备技能](#必备技能)
  - [实用工具](#实用工具)
  - [学习资源](#学习资源)

---

## AI Agent（智能代理）

### 什么是 AI Agent？

AI Agent（智能代理）是能够**自主理解、规划、执行任务**的智能系统。与传统的被动问答式 AI 不同，Agent 能够：

- 🔍 **主动感知** - 接收并理解多模态输入（文本、图像、音频、文件等）
- 🧠 **推理规划** - 分析任务目标，制定执行计划
- 🎯 **工具调用** - 自主调用 API、文件系统、浏览器等外部工具
- 🔄 **反思迭代** - 从执行结果中学习，自我修正
- 📝 **长期记忆** - 跨会话保持上下文和关键信息

> 简单来说：AI Agent = 大语言模型 + 工具能力 + 记忆系统 + 自主决策

### 核心能力详解

#### 1. 🔍 感知环境 (Perception)

Agent 通过多种方式感知外部世界：

| 感知方式 | 描述 | 示例 |
|---------|------|------|
| 文本输入 | 用户对话、文档内容 | 聊天、邮件 |
| 工具返回 | API 响应、执行结果 | 搜索结果、数据库查询 |
| 文件内容 | 读取本地/云端文件 | PDF、图片元数据 |
| 系统状态 | 时间、位置、设备信息 | 时间戳、GPS |

**实现要点：**
```python
# 典型的感知处理流程
def perceive(user_input, tools_result, memory):
    context = {
        "user_message": user_input,
        "tool_outputs": tools_result,
        "historical_context": memory.recall(),
        "system_state": get_system_state()
    }
    return context
```

#### 2. 🧠 推理规划 (Reasoning & Planning)

Agent 的"大脑"部分，负责将复杂任务拆解为可执行步骤：

**常用规划方法：**

| 方法 | 描述 | 适用场景 |
|------|------|----------|
| Chain of Thought (CoT) | 逐步推理，展示思考过程 | 数学、逻辑问题 |
| Tree of Thoughts (ToT) | 多路径探索，选择最优 | 复杂决策 |
| ReAct | 推理+行动交替 | 需要工具调用的任务 |
| Plan-and-Execute | 先规划后执行 | 多步骤复杂任务 |
| Reflexion | 执行后反思改进 | 试错类任务 |

**ReAct 模式示例：**
```
Thought: 用户想知道北京天气，需要调用天气API
Action: 调用 weather_get API
Observation: 天气晴，25°C
Thought: 得到天气信息，可以回答用户了
Final Answer: 北京今天天气晴朗，气温25°C
```

#### 3. 🎯 自主执行 (Tool Execution)

Agent 通过调用工具完成具体操作：

**常见工具类型：**

| 工具类型 | 功能 | 示例 |
|---------|------|------|
| 🔍 搜索工具 | 获取实时信息 | 百度搜索、维基百科 |
| 🌐 浏览器 | 网页自动化 | 抓取、填表、点击 |
| 💻 代码执行 | 运行代码 | Python、JavaScript |
| 📁 文件操作 | 读写文件 | 读取、写入、删除 |
| 📧 通信工具 | 发送消息 | 邮件、QQ、Telegram |
| 🔔 提醒工具 | 定时通知 | 日程提醒、闹钟 |

**工具调用格式示例：**
```json
{
  "name": "weather_get",
  "arguments": {
    "location": "北京",
    "format": "celsius"
  }
}
```

#### 4. 🔄 反思迭代 (Reflection & Iteration)

Agent 能够从结果中学习，改进后续行为：

```python
# 反思机制示例
def reflect(result, expected):
    if result == expected:
        return "成功，保持当前策略"
    else:
        # 分析失败原因
        error_type = analyze_error(result, expected)
        # 调整策略
        return adjust_strategy(error_type)
```

**迭代优化策略：**
- 🔁 **重试机制** - 失败后换个方法再试
- 🔀 **备选方案** - 主方案失败使用 Plan B
- 📊 **结果评估** - 自我评估输出质量
- 🧹 **错误学习** - 记录失败模式避免重复

### Agent 架构深度解析

```
┌─────────────────────────────────────────────────────────────────┐
│                        User Input                                │
│                   (用户输入、多模态感知)                          │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    📥 Input Processor                            │
│              (输入解析、意图识别、实体提取)                        │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                   🧠 Planning Module                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • 任务拆解 (Task Decomposition)                          │   │
│  │  • 思维链推理 (Chain of Thought)                          │   │
│  │  • 目标规划 (Goal Planning)                              │   │
│  │  • 优先级排序 (Priority Sorting)                         │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                  🔧 Tool Manager                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • 工具选择 (Tool Selection)                             │   │
│  │  • 参数构建 (Parameter Building)                         │   │
│  │  • 执行调度 (Execution Scheduling)                       │   │
│  │  • 错误处理 (Error Handling)                             │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    🛠️ Tool Execution                             │
│        (API调用、文件系统、浏览器、代码执行、外部服务)              │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                   📦 Memory System                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │  Working     │  │  Short-term  │  │  Long-term   │         │
│  │  Memory      │  │  Memory      │  │  Memory      │         │
│  │  (上下文)     │  │  (会话记忆)   │  │  (向量存储)   │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                    📤 Output Generator                           │
│              (结果整理、格式化输出、响应生成)                      │
└─────────────────────────┬───────────────────────────────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      💬 Output/Action                            │
│                    (最终回复/执行动作)                            │
└─────────────────────────────────────────────────────────────────┘
```

### 主流 Agent 框架对比

#### 1. LangChain

| 项目 | 详情 |
|------|------|
| **官网** | https://python.langchain.com |
| **语言** | Python, JavaScript/TypeScript |
| **特点** | 生态最丰富，组件完善，LCEL 表达式 |
| **优点** | 文档详尽、社区活跃、集成广泛 |
| **缺点** | 学习曲线较陡、版本迭代快 |
| **适用** | 快速原型、企业级应用 |

**核心概念：**
- **LangChain Expression Language (LCEL)** - 声明式组合 chains
- **LangChain Agents** - 预建 Agent 模板
- **LangSmith** - 调试和监控平台

**Hello World 示例：**
```python
from langchain_openai import ChatOpenAI
from langchain.prompts import ChatPromptTemplate
from langchain.schema import StrOutputParser

llm = ChatOpenAI(model="gpt-4")
prompt = ChatPromptTemplate.from_template("{topic} 的三个核心要点是什么？")
output_parser = StrOutputParser()

chain = prompt | llm | output_parser
result = chain.invoke({"topic": "人工智能"})
print(result)
```

#### 2. LangGraph

| 项目 | 详情 |
|------|------|
| **官网** | https://langchain-ai.github.io/langgraph/ |
| **语言** | Python |
| **特点** | 有状态工作流，支持循环和条件分支 |
| **优点** | 精确控制流程，易于调试 |
| **缺点** | 上手门槛较高 |
| **适用** | 复杂多步骤任务 |

**架构特点：**
- 基于有向无环图 (DAG) 的工作流
- 支持节点状态持久化
- 内置错误处理和重试机制

#### 3. AutoGen

| 项目 | 详情 |
|------|------|
| **官网** | https://microsoft.github.io/autogen/ |
| **语言** | Python |
| **特点** | 微软出品，多 Agent 协作框架 |
| **优点** | 多 Agent 协作强、可定制性高 |
| **缺点** | 文档较少、资源消耗大 |
| **适用** | 团队协作、复杂对话系统 |

**核心概念：**
- **AssistantAgent** - AI 助手角色
- **UserProxyAgent** - 用户代理，执行代码
- **GroupChat** - 多 Agent 群聊

#### 4. CrewAI

| 项目 | 详情 |
|------|------|
| **官网** | https://docs.crewai.com/ |
| **语言** | Python |
| **特点** | 角色扮演 Agent，任务分派清晰 |
| **优点** | 上手简单、任务拆分直观 |
| **缺点** | 灵活性受限 |
| **适用** | 内容创作、研究分析 |

**核心概念：**
- **Agents** - 具有特定角色的 AI
- **Tasks** - 具体任务定义
- **Crew** - Agent 团队编排
- **Processes** - 任务执行策略（顺序/层级）

#### 5. OpenClaw

| 项目 | 详情 |
|------|------|
| **官网** | https://docs.openclaw.ai |
| **语言** | Node.js |
| **特点** | 开源 AI Agent 平台，多渠道接入 |
| **优点** | 支持 QQ/Telegram/Discord、插件化设计 |
| **缺点** | 社区较小 |
| **适用** | 个人助手、社区机器人 |

#### 框架对比总结

| 框架 | 上手难度 | 多 Agent | 工具集成 | 状态管理 | 适用场景 |
|------|----------|----------|----------|----------|----------|
| LangChain | ⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | 通用场景 |
| LangGraph | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 复杂工作流 |
| AutoGen | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐ | 多 Agent 协作 |
| CrewAI | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | 任务分派 |
| OpenClaw | ⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | 多平台机器人 |

### Agent 类型详解

#### 1. 🤖 单一 Agent (Single Agent)

独立完成任务的 Agent，是最基础的类型。

```python
# 单一 Agent 结构
class SingleAgent:
    def __init__(self, llm, tools, memory):
        self.llm = llm          # 大语言模型
        self.tools = tools      # 工具集
        self.memory = memory    # 记忆系统
    
    def run(self, task):
        # 1. 理解任务
        # 2. 规划步骤
        # 3. 执行工具
        # 4. 返回结果
```

**适用场景：**
- 简单问答
- 数据查询
- 文件处理
- 基础自动化

#### 2. 👥 多 Agent 协作 (Multi-Agent)

多个 Agent 协同工作，各司其职。

```
┌─────────────────────────────────────────────────────────┐
│                    Multi-Agent System                    │
├─────────────────────────────────────────────────────────┤
│    ┌──────────┐    ┌──────────┐    ┌──────────┐     │
│    │  Agent   │    │  Agent   │    │  Agent   │     │
│    │   A      │◄──►│   B      │◄──►│   C      │     │
│    │ (规划)    │    │ (执行)    │    │ (审核)    │     │
│    └──────────┘    └──────────┘    └──────────┘     │
│         │               │               │              │
│         └───────────────┴───────────────┘              │
│                         │                               │
│                    ┌────▼────┐                          │
│                    │  Manager │                         │
│                    │  (协调)   │                         │
│                    └─────────┘                          │
└─────────────────────────────────────────────────────────┘
```

**协作模式：**
- 🔄 **顺序执行** - A → B → C 依次执行
- ⚡ **并行执行** - A、B、C 同时执行
- 🌳 **树状结构** - 主管 Agent 分发任务给子 Agent
- 🔀 **网状结构** - Agent 自由通信协作

#### 3. 🔄 ReAct Agent

推理（Reasoning）+ 行动（Acting）交替进行。

```python
# ReAct 循环
def react_agent(task, max_iterations=10):
    thought = "让我思考这个问题..."
    
    for i in range(max_iterations):
        # 推理步骤
        action = decide_action(thought)
        
        # 执行动作
        result = execute_tool(action)
        
        # 观察结果
        observation = parse_result(result)
        
        # 基于观察更新思考
        thought = update_thought(thought, observation)
        
        if is_complete(thought):
            return final_answer(thought)
    
    return "达到最大迭代次数"
```

#### 4. 📝 Code Agent

专注于代码编写和调试的 Agent。

**核心能力：**
- 🖥️ **代码生成** - 根据需求写代码
- 🐛 **代码调试** - 定位并修复 bug
- 📖 **代码解释** - 解读代码逻辑
- 🔄 **代码重构** - 优化代码结构
- ✅ **单元测试** - 生成测试用例

**工具集：**
```python
code_agent_tools = [
    "file_read",        # 读取代码文件
    "file_write",       # 写入代码
    "exec",            # 执行代码
    "git",            # Git 操作
    "search",         # 搜索解决方案
    "browser"         # 查文档
]
```

#### 5. 🔍 Research Agent

专注于信息收集和分析的 Agent。

**工作流程：**
```
用户需求 → 搜索计划 → 多源搜索 → 信息整合 → 分析报告 → 最终输出
```

**数据源：**
- 🌐 网页搜索
- 📚 学术论文
- 📰 新闻资讯
- 💾 数据库
- 📄 PDF/文档

### 实战 Prompt 模板

#### 基础 Agent Prompt

```
你是一个专业的 AI Agent，负责帮助用户完成任务。

## 你的能力
- 理解和分析用户需求
- 制定合理的执行计划
- 调用合适的工具完成任务
- 提供清晰的结果反馈

## 工作流程
1. 理解用户输入
2. 判断是否需要工具
3. 如需工具，说明要做什么
4. 执行后返回结果

## 注意事项
- 保持简洁专业的回复
- 遇到问题主动寻求帮助
- 复杂任务分步骤执行
```

#### 复杂任务 Agent Prompt

```
你是一个高级任务规划 Agent，擅长处理复杂的多步骤任务。

## 任务分析
收到任务后，请：
1. 理解任务目标和约束条件
2. 识别所需信息和工具
3. 制定详细的执行计划
4. 预估可能的风险

## 执行策略
- 使用分治法将大任务拆分为小任务
- 每个子任务确保可独立执行
- 记录中间结果便于回溯
- 完成后进行结果验证

## 反思机制
完成关键步骤后，问自己：
- 结果是否符合预期？
- 是否有更好的方法？
- 需要调整后续计划吗？
```

---

## MCP（模型上下文协议）

### 什么是 MCP？

**MCP (Model Context Protocol)** 是由 Anthropic（Claude 的开发商）提出的**开放标准协议**，旨在解决 AI 模型与外部世界连接的问题。

> 想象一下：如果 USB 是设备的通用接口，那么 MCP 就是 AI 模型的"USB 接口"。

#### 核心价值

| 价值 | 说明 |
|------|------|
| 🔓 **开放标准** | 厂商中立，任何人都可以实现 |
| 🔗 **互联互通** | 一次开发，处处运行 |
| 🛡️ **安全可控** | 权限清晰，可审计 |
| 📈 **可扩展** | 轻松添加新工具 |

### MCP 协议详解

#### 协议架构

```
┌─────────────────────────────────────────────────────────────────┐
│                         MCP Host                                │
│                    (AI 应用 / Claude Desktop)                    │
├─────────────────────────────────────────────────────────────────┤
│    ┌─────────────────────────────────────────────────────────┐   │
│    │                    MCP Client                           │   │
│    │  • 管理连接                                             │   │
│    │  • 序列化请求                                           │   │
│    │  • 处理响应                                             │   │
│    └────────────────────────┬────────────────────────────────┘   │
│                             │                                   │
│                    ┌────────▼────────┐                          │
│                    │   JSON-RPC 2.0  │                          │
│                    │   (通信协议)     │                          │
│                    └────────┬────────┘                          │
│                             │                                   │
└─────────────────────────────┼───────────────────────────────────┘
                              │
                    ┌─────────▼─────────┐
                    │    MCP Server     │
                    │  (工具提供者)      │
                    ├───────────────────┤
                    │  • tools/list     │
                    │  • tools/call     │
                    │  • resources/*    │
                    │  • prompts/*      │
                    └───────────────────┘
```

#### 核心概念

| 概念 | 说明 |
|------|------|
| **MCP Host** | 发起请求的 AI 应用 |
| **MCP Client** | 协议客户端，负责通信 |
| **MCP Server** | 提供工具和资源的服务器 |
| **Tools** | 可执行的函数 |
| **Resources** | 可读取的数据 |
| **Prompts** | 预定义的提示模板 |

### MCP Server 开发

#### 1. 基础结构

```python
from mcp.server import Server
from mcp.types import Tool, TextContent
import asyncio

# 创建服务器
app = Server("my-weather-server")

# 注册工具
@app.list_tools()
async def list_tools():
    return [
        Tool(
            name="get_weather",
            description="获取指定城市的天气信息",
            inputSchema={
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "城市名称"
                    }
                },
                "required": ["city"]
            }
        )
    ]

# 处理工具调用
@app.call_tool()
async def call_tool(name: str, arguments: dict):
    if name == "get_weather":
        city = arguments["city"]
        # 获取天气逻辑
        return [TextContent(type="text", text=f"{city}今天天气晴朗")]
    
    raise ValueError(f"Unknown tool: {name}")

# 启动服务器
if __name__ == "__main__":
    asyncio.run(app.run())
```

#### 2. 标准工具定义

```json
{
  "name": "weather_get",
  "description": "获取指定位置的天气信息",
  "inputSchema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "城市名称，如：北京、上海"
      },
      "units": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "default": "celsius",
        "description": "温度单位"
      }
    },
    "required": ["location"]
  }
}
```

#### 3. Resources 定义

```python
@app.list_resources()
async def list_resources():
    return [
        Resource(
            uri="weather://current",
            name="current_weather",
            description="当前天气数据",
            mimeType="application/json"
        )
    ]

@app.read_resource()
async def read_resource(uri: str):
    if uri == "weather://current":
        return json.dumps(get_current_weather())
```

### 与 Tool Calling 对比

| 特性 | Tool Calling | MCP |
|------|-------------|-----|
| **标准化程度** | 厂商私有方案 | 开放协议 |
| **跨平台支持** | 仅限同一厂商 | 任意平台 |
| **工具发现** | 运行时定义 | 静态声明 |
| **资源访问** | 不支持 | 支持 |
| **提示模板** | 不支持 | 支持 |
| **状态管理** | 无 | 有 session |
| **复杂性** | 简单 | 更规范 |

#### Tool Calling 示例（OpenAI）

```python
# OpenAI Function Calling
response = client.chat.completions.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "北京天气怎么样？"}],
    tools=[{
        "type": "function",
        "function": {
            "name": "get_weather",
            "parameters": {
                "type": "object",
                "properties": {"location": {"type": "string"}},
                "required": ["location"]
            }
        }
    }]
)
```

#### MCP 示例（通用）

```python
# MCP 方式 - 工具声明与调用分离
# 1. 声明工具
tools = [
    {
        "name": "get_weather",
        "description": "获取天气",
        "inputSchema": {...}
    }
]

# 2. 发现工具
available_tools = mcp_client.list_tools()

# 3. 调用工具
result = mcp_client.call_tool("get_weather", {"location": "北京"})
```

### MCP 生态资源

#### 官方资源

| 资源 | 链接 |
|------|------|
| 📖 官方文档 | https://modelcontextprotocol.io |
| 🐙 GitHub | https://github.com/modelcontextprotocol |
| 📦 SDK (Python) | `pip install mcp` |
| 📦 SDK (TypeScript) | `@modelcontextprotocol/sdk` |

#### 社区 Server

| Server | 功能 |
|--------|------|
| `mcp-server-filesystem` | 文件系统操作 |
| `mcp-server-git` | Git 操作 |
| `mcp-server-github` | GitHub API |
| `mcp-server-puppeteer` | 浏览器自动化 |
| `mcp-server-sqlite` | SQLite 数据库 |

### 优势

- **🔓 开放标准** - 厂商中立，社区驱动
- **🔗 互联互通** - 一次开发，处处运行
- **🛡️ 安全可控** - 权限清晰，审计友好
- **📈 可扩展** - 轻松添加新工具

### 与 Tool Calling 的区别

| 特性 | Tool Calling | MCP |
|------|-------------|-----|
| 标准化 | 厂商私有 | 开放协议 |
| 生态 | 封闭 | 开放 |
| 复杂度 | 简单 | 更规范 |
| 适用场景 | 单厂商 | 跨系统 |

---

## Skill（技能系统）

### 什么是 Skill？

**Skill（技能）** 是一组预定义的指令、工具和资源的**封装单元**，让 AI 能够执行特定领域或场景的任务。

> Skill = 能力封装 = 指令 + 工具 + 资源 + 触发条件

**为什么需要 Skill？**
- 🎯 **专业化** - 特定领域专项能力
- 🔄 **可复用** - 一次开发，多次使用
- 📦 **易分享** - 打包分发很方便
- 🧩 **可组合** - 多个 Skill 协同工作

### Skill 结构详解

```
my-awesome-skill/
├── SKILL.md                 # ⭐ 必需：技能定义文件
├── README.md                # 可选：使用说明
├── scripts/                 # 可选：辅助脚本
│   ├── setup.sh            # 安装脚本
│   └── helpers.py          # 辅助函数
├── assets/                  # 可选：静态资源
│   ├── icons/             # 图标
│   └── templates/         # 模板
├── config.json             # 可选：配置文件
└── tests/                  # 可选：测试文件
    └── test_skill.py
```

### SKILL.md 完整字段

```yaml
# ========== 基础信息 ==========
name: skill-name            # 技能名称（英文唯一标识）
displayName: 中文名称        # 显示名称
description: 技能描述       # 一句话说明技能作用
version: 1.0.0             # 语义化版本号
author: Your Name          # 作者
license: MIT               # 开源许可证

# ========== 定位信息 ==========
location: /path/to/skill   # 技能路径
category: 工具类           # 分类（工具类/集成类/自动化类）
tags:                      # 标签（用于搜索）
  - 天气
  - 查询
  - API

# ========== 能力定义 ==========
capabilities:              # 能力列表
  - weather_query         # 能力标识
  - location_based        # 位置查询

# ========== 工具依赖 ==========
tools:                    # 需要的工具
  - name: exec            # 工具名称
    description: 执行命令  # 工具用途
    required: true        # 是否必需
  - name: browser
    description: 浏览器控制
    required: false

# ========== 触发条件 ==========
triggers:                 # 触发关键词
  - 天气
  - 查询天气
  - weather
  - "今天热吗"

# ========== 配置项 ==========
config:
  defaultLocation: 北京    # 默认位置
  units: celsius          # 温度单位
  apiKey:                  # API 密钥（可加密存储）
    env: WEATHER_API_KEY  # 从环境变量读取

# ========== 使用示例 ==========
examples:
  - user: "北京天气怎么样"
    expected: 返回北京天气信息
  - user: "明天上海下雨吗"
    expected: 返回上海降水概率
```

### Skill 设计模式

#### 1. 单一职责模式

```
一个 Skill 只做一件事
```

✅ 好例子：
- `skill-weather` - 只负责天气查询
- `skill-calendar` - 只负责日历管理
- `skill-translate` - 只负责翻译

❌ 坏例子：
- `skill-all-in-one` - 天气+日历+翻译+...

#### 2. 组合模式

```
多个小 Skill 组合成复杂能力
```

```
┌─────────────────────────────────────────┐
│           Weather Plus Skill            │
├─────────────────────────────────────────┤
│  组合自:                                 │
│  • skill-weather (天气查询)              │
│  • skill-location (位置服务)            │
│  • skill-notify (通知推送)              │
└─────────────────────────────────────────┘
```

#### 3. 层次模式

```
Skill 分层，底层提供基础能力，上层提供高级能力
```

```
┌─────────────────────────────────────────┐
│           High-level Skills             │
│  (业务场景：旅行助手、办公自动化)         │
├─────────────────────────────────────────┤
│           Mid-level Skills              │
│  (功能模块：天气、地图、邮件)            │
├─────────────────────────────────────────┤
│           Low-level Skills              │
│  (基础能力：HTTP、文件、数据库)          │
└─────────────────────────────────────────┘
```

### Skill 开发实战

#### 步骤 1：创建 Skill 骨架

```bash
# 创建目录
mkdir -p skill-my-weather/{scripts,assets}

# 创建 SKILL.md
cat > skill-my-weather/SKILL.md << 'EOF'
# Weather Skill

获取指定城市的天气信息。

## 能力
- 查询当前天气
- 查询天气预报
- 天气预警提醒

## 触发
- "天气"
- "今天热吗"
- "会下雨吗"

## 使用
```
北京天气怎么样？
上海明天天气
```
EOF
```

#### 步骤 2：实现核心逻辑

```python
# scripts/weather.py
import requests
import os

def get_weather(city, days=1):
    api_key = os.getenv("WEATHER_API_KEY")
    url = f"https://api.weather.com/v3/{city}"
    
    response = requests.get(url, params={"key": api_key})
    data = response.json()
    
    return format_weather(data, days)

def format_weather(data, days):
    result = []
    for i in range(days):
        day = data["daily"][i]
        result.append(
            f"{day['date']}: {day['weather']}, "
            f"温度 {day['temp_min']}~{day['temp_max']}°C"
        )
    return "\n".join(result)
```

#### 步骤 3：配置触发

```yaml
# SKILL.md 中添加触发条件
triggers:
  - 天气
  - 查询天气
  - weather in
  - ".*天.*怎么样"
  - ".*天.*如何"
```

#### 步骤 4：测试与发布

```bash
# 本地测试
clawhub test skill-my-weather

# 发布到 ClawHub
clawhub publish skill-my-weather
```

### Skill 与 Tool 的关系

```
Tool (工具)     →     Skill (技能)
具体操作               能力封装
低层次                高层次
单一功能              复杂场景
```

---

## OpenClaw 框架

### 什么是 OpenClaw？

**OpenClaw** 是一个开源的 AI Agent 平台，基于 Node.js 开发，支持多种通讯渠道，让 AI 能够通过 QQ、Telegram、Discord 等平台与用户交互。

> 官方文档：https://docs.openclaw.ai
> GitHub：https://github.com/openclaw/openclaw

### 核心特性详解

| 特性 | 说明 |
|------|------|
| 🌐 **多渠道接入** | 支持 QQ、Telegram、Discord、Slack、WhatsApp 等 |
| 🧠 **记忆系统** | 短期记忆 + 长期记忆，支持向量存储 |
| 🔌 **MCP 支持** | 内置 MCP Server 和 Client |
| ⚙️ **Skill 系统** | 插件化技能扩展 |
| 🔔 **定时任务** | Cron 定时执行，支持一次性提醒 |
| 💬 **对话管理** | 多会话、上下文保持、子会话 |
| 🔒 **安全控制** | 权限管理、操作审计 |

### 架构深度解析

```
┌──────────────────────────────────────────────────────────────────────┐
│                         OpenClaw Gateway                              │
│                         (统一入口/路由)                                │
├──────────────────────────────────────────────────────────────────────┤
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐   │
│  │   QQ      │  │ Telegram  │  │ Discord   │  │  Others    │   │
│  │  Channel  │  │  Channel   │  │  Channel  │  │  Channel   │   │
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘   │
│                                                                      │
│  [消息队列] ←──[Channel Router]←──[各渠道消息]                        │
├──────────────────────────────────────────────────────────────────────┤
│                          Core Engine                                  │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐   │
│  │  Session   │  │  Memory    │  │   Skills   │  │    MCP     │   │
│  │  Manager   │  │  System    │  │  Manager   │  │   Client   │   │
│  │            │  │            │  │            │  │            │   │
│  │ • 创建     │  │ • 工作记忆  │  │ • 加载     │  │ • 连接     │   │
│  │ • 销毁     │  │ • 短期记忆  │  │ • 匹配     │  │ • 调用     │   │
│  │ • 恢复     │  │ • 长期记忆  │  │ • 执行     │  │ • 资源     │   │
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘   │
├──────────────────────────────────────────────────────────────────────┤
│                          Tool Layer                                   │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐│
│  │  exec  │ │  read  │ │ write  │ │browser │ │  tts   │ │ nodes  ││
│  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘ └────────┘│
│                                                                      │
│  [工具执行器] ←──[Tool Router]←──[Skill/自定义工具]                   │
└──────────────────────────────────────────────────────────────────────┘
```

### 核心概念详解

#### 1. Session（会话）

每个对话创建一个独立会话，会话之间相互隔离。

```javascript
// 会话结构
{
  id: "session_xxx",           // 会话 ID
  channel: "qqbot",            // 来源渠道
  userId: "user_xxx",          // 用户 ID
  context: [],                 // 消息历史
  metadata: {},                // 元数据
  createdAt: 1700000000000,   // 创建时间
  lastActive: 1700000000000   // 最后活跃时间
}
```

**会话类型：**
- **主会话** - 用户直接对话
- **子会话 (Sub-agent)** - Agent 衍生的独立会话
- **隔离会话** - 定时任务专用

#### 2. Memory（记忆）

OpenClaw 采用三级记忆体系：

| 记忆类型 | 存储位置 | 生命周期 | 用途 |
|---------|---------|---------|------|
| **工作记忆** | 内存 | 会话期间 | 当前上下文 |
| **短期记忆** | `memory/YYYY-MM-DD.md` | 1-7天 | 日常记录 |
| **长期记忆** | `MEMORY.md` | 长期 | 重要信息 |

```markdown
# memory/2025-01-25.md
## 今天做了什么
- 帮用户整理了 AI 知识库
- 配置了定时提醒

## 待办
- [ ] 优化 Skill 文档

---

# MEMORY.md
## 重要信息
- 用户偏好：简洁风格
- 常用技能：天气、提醒、日历

## 学习记录
- 2025-01: 掌握 MCP 协议
```

#### 3. Skill（技能）

可安装的扩展包，通过 `SKILL.md` 定义。

**安装方式：**
```bash
# 从 ClawHub 安装
clawhub install skill-name

# 本地安装
clawhub install ./path/to/skill
```

**全局 Skill 位置：** `~/.openclaw/skills/`

**工作区 Skill 位置：** `~/.openclaw/workspace/skills/`

#### 4. Cron（定时任务）

支持一次性提醒和周期性任务。

**一次性提醒示例：**
```json
{
  "name": "会议提醒",
  "schedule": {
    "kind": "at",
    "atMs": 1772095908458
  },
  "payload": {
    "kind": "agentTurn",
    "message": "提醒用户：会议还有10分钟开始",
    "deliver": true,
    "channel": "qqbot",
    "to": "user_id"
  }
}
```

**周期性任务示例：**
```json
{
  "name": "每日天气",
  "schedule": {
    "kind": "cron",
    "expr": "0 8 * * *",
    "tz": "Asia/Shanghai"
  },
  "payload": {...}
}
```

### 文件结构详解

```
~/.openclaw/
├── config.yaml               # ⭐ 主配置文件
├── skills/                   # 全局技能目录
│   └── my-skill/
│       └── SKILL.md
├── extensions/               # 渠道插件
│   ├── qqbot/              # QQ 插件
│   ├── telegram/           # Telegram 插件
│   ├── discord/            # Discord 插件
│   ├── slack/              # Slack 插件
│   └── whatsapp/           # WhatsApp 插件
└── workspace/                # 工作区（你的AI领地）
    ├── AGENTS.md           # AI 行为规范
    ├── SOUL.md             # AI 灵魂设定
    ├── USER.md             # 用户信息
    ├── MEMORY.md           # 长期记忆
    ├── IDENTITIY.md        # AI 身份设定
    ├── HEARTBEAT.md        # 心跳任务配置
    └── memory/              # 短期记忆目录
        └── YYYY-MM-DD.md   # 每日记录
```

### 常用命令详解

| 命令 | 说明 |
|------|------|
| `openclaw gateway start` | 启动 Gateway 服务 |
| `openclaw gateway stop` | 停止 Gateway 服务 |
| `openclaw gateway restart` | 重启 Gateway 服务 |
| `openclaw status` | 查看运行状态 |
| `openclaw configure --section qqbot` | 配置 QQ 机器人 |
| `clawhub install <skill>` | 安装技能 |
| `clawhub search <keyword>` | 搜索技能 |
| `clawhub publish <skill>` | 发布技能 |

### 配置详解

#### config.yaml 基本结构

```yaml
# 核心配置
gateway:
  host: "0.0.0.0"
  port: 18789
  authToken: "your-token"

# 模型配置
model:
  provider: "openai"  # 或 anthropic/minimax/ollama
  model: "gpt-4"
  apiKey: "${OPENAI_API_KEY}"

# 渠道配置
channels:
  qqbot:
    enabled: true
    uin: 123456789
    password: "${QQ_PASSWORD}"
    
  telegram:
    enabled: true
    botToken: "${TELEGRAM_BOT_TOKEN}"

# 技能配置
skills:
  autoLoad: true
  directories:
    - ~/.openclaw/skills
    - ~/.openclaw/workspace/skills

# 定时任务
cron:
  enabled: true
  maxJobs: 100
```

---

## 相关工具与资源

### 🔧 开发工具

| 工具 | 用途 |
|------|------|
| Node.js | 运行环境（推荐 v18+） |
| npm/yarn | 包管理 |
| TypeScript | 开发语言 |
| Docker | 容器化部署 |
| VS Code | 代码编辑器 |

### 📦 必备技能

| 技能 | 说明 |
|------|------|
| **Git** | 版本控制，必备技能 |
| **Markdown** | 文档编写，OpenClaw 主要格式 |
| **API 调用** | RESTful 接口调用 |
| **JSON/YAML** | 配置文件格式 |

### 🛠️ 实用工具

| 工具 | 说明 | 文档位置 |
|------|------|----------|
| **obsidian** | 笔记管理 | `~/.openclaw/workspace/skills/obsidian` |
| **notion** | 项目管理 | `~/.openclaw/workspace/skills/notion` |
| **github** | 代码托管 | `~/.openclaw/workspace/skills/github` |
| **feishu** | 飞书集成 | 飞书文档/云空间/权限/wiki |
| **weather** | 天气查询 | `~/.openclaw/workspace/skills/weather` |

### 📖 学习资源

| 资源 | 链接 |
|------|------|
| 📚 OpenClaw 文档 | https://docs.openclaw.ai |
| 🔌 Anthropic MCP 规范 | https://modelcontextprotocol.io |
| ⛓️ LangChain 文档 | https://python.langchain.com |
| 💬 GitHub Community | https://discord.com/invite/clawd |
| 🐙 OpenClaw GitHub | https://github.com/openclaw/openclaw |
| 🛒 ClawHub 市场 | https://clawhub.com |

---

## 附录：常见问题

### Q1: 如何让 AI 记住偏好？
在 `MEMORY.md` 中记录用户偏好，AI 会在每次会话开始时读取。

### Q2: 如何添加新技能？
1. 在 `~/.openclaw/workspace/skills/` 创建技能目录
2. 编写 `SKILL.md` 定义技能
3. 重启 Gateway 或使用 `clawhub install`

### Q3: 如何定时提醒？
使用 Cron 功能，设置 `atMs`（一次性）或 `expr`（周期性）。

### Q4: 如何接入更多渠道？
安装对应的扩展插件（如 slack、whatsapp），并在 config.yaml 中配置。

---

> 📝 **最后更新：2025年**
> 
> 欢迎贡献！提交 PR 或 Issue 来完善这个知识库～
> 
> GitHub: https://github.com/openclaw/ai-study-knowledgebase
| npm/yarn | 包管理 |
| TypeScript | 开发语言 |
| Docker | 容器化 |

### 📦 必备技能

- **Git** - 版本控制
- **Markdown** - 文档编写
- **API** - 接口调用
- **JSON/YAML** - 配置管理

### 🛠️ 实用工具

- **obsidian** - 笔记管理
- **notion** - 项目管理
- **github** - 代码托管
- **feishu** - 飞书集成
- **weather** - 天气查询

### 📖 学习资源

- [OpenClaw 文档](https://docs.openclaw.ai)
- [Anthropic MCP 规范](https://modelcontextprotocol.io)
- [LangChain 文档](https://python.langchain.com)
- [GitHub Community](https://discord.com/invite/clawd)

---

> 📝 最后更新：2025年
> 
> 欢迎贡献！提交 PR 或 Issue 来完善这个知识库～
