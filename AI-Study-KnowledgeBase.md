# 🤖 AI 学习知识库

> 涵盖 MCP、Skill、AI Agent、OpenClaw 等前沿技术

---

## 📚 目录

- [AI Agent（智能代理）](#ai-agent智能代理)
- [MCP（模型上下文协议）](#mcp模型上下文协议)
- [Skill（技能系统）](#skill技能系统)
- [OpenClaw 框架](#openclaw-框架)
- [相关工具与资源](#相关工具与资源)

---

## AI Agent（智能代理）

### 什么是 AI Agent？

AI Agent 是能够自主理解、规划、执行任务的智能系统。它不仅能回答问题，还能完成复杂的多步骤操作。

### 核心能力

- **🔍 感知环境** - 接收并理解输入（文本、图像、音频等）
- **🧠 推理规划** - 分析任务，制定执行计划
- **🎯 自主执行** - 调用工具完成操作
- **🔄 反思迭代** - 从结果中学习改进

### Agent 架构

```
┌─────────────────────────────────────────────┐
│              User Input                     │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│           Planning Module                   │
│  (任务拆解、思维链、推理)                     │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│            Tool Execution                    │
│  (API调用、文件系统、浏览器等)                │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│           Memory System                      │
│  (短期记忆、长期记忆、向量存储)                │
└─────────────────┬───────────────────────────┘
                  ▼
┌─────────────────────────────────────────────┐
│             Output/Action                     │
└─────────────────────────────────────────────┘
```

### 主流 Agent 框架

| 框架 | 特点 | 语言 |
|------|------|------|
| LangChain | 丰富生态，LCEL表达式 | Python/JS |
| LangGraph | 有状态工作流 | Python |
| AutoGen | 多Agent协作 | Python |
| CrewAI | 角色扮演Agent | Python |
| OpenClaw | 开源AI Agent平台 | Node.js |

### Agent 类型

- **🤖 单一Agent** - 独立完成任务的Agent
- **👥 Multi-Agent** - 多个Agent协作
- **🔄 ReAct Agent** - 推理+行动结合
- **📝 Code Agent** - 编程专用Agent
- **🔍 Research Agent** - 研究搜索Agent

---

## MCP（模型上下文协议）

### 什么是 MCP？

MCP (Model Context Protocol) 是 Anthropic 提出的开放协议，旨在标准化 AI 模型与外部工具、数据源的连接方式。

### 核心概念

```
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│   Host      │◄────►│    MCP      │◄────►│   Tool      │
│  (AI模型)   │      │   Server    │      │  (工具)     │
└─────────────┘      └─────────────┘      └─────────────┘
```

### MCP 组成

1. **🔌 MCP Server** - 提供工具和资源的服务器
2. **🔧 Tools** - 可执行的函数操作
3. **📦 Resources** - 可读取的数据资源
4. **💬 Prompts** - 预定义的提示模板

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

Skill（技能）是一组预定义的指令、工具和资源的封装，让 AI 能够执行特定领域或场景的任务。

### Skill 结构

```
my-skill/
├── SKILL.md          # 技能定义文件（必需）
├── scripts/          # 辅助脚本
├── assets/           # 静态资源
└── config.json       # 配置文件
```

### SKILL.md 核心字段

```yaml
name: 技能名称
description: 技能描述
location: 技能路径
tools:
  - tool1
  - tool2
capabilities:
  - capability1
triggers:
  - 触发关键词
```

### Skill 设计原则

1. **🎯 单一职责** - 一个Skill专注一件事
2. **🔄 可复用** - 通用设计，避免硬编码
3. **📝 自描述** - SKILL.md清晰完整
4. **🧪 可测试** - 有明确的验证方式

### Skill 示例

- **📅 日历管理** - 创建事件、查询日程
- **📧 邮件处理** - 发送邮件、读取收件箱
- **🌐 网页抓取** - 爬取页面、提取内容
- **💻 代码执行** - 运行代码、解释结果
- **🔔 定时提醒** - 设置提醒、发送通知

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

OpenClaw 是一个开源的 AI Agent 平台，支持多种通讯渠道（QQ、Telegram、Discord等），提供 MCP、Skill、记忆系统等能力。

### 核心特性

- **🌐 多渠道接入** - QQ、Telegram、Discord、Slack 等
- **🧠 记忆系统** - 短期记忆 + 长期记忆 (MEMORY.md)
- **🔌 MCP 支持** - 内置 MCP Server/Client
- **⚙️ Skill 系统** - 插件化技能扩展
- **🔔 定时任务** - Cron 定时执行
- **💬 对话管理** - 多会话、上下文保持

### 架构概览

```
┌──────────────────────────────────────────────────────┐
│                    OpenClaw Gateway                   │
├──────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │   Channel   │  │   Channel   │  │   Channel   │   │
│  │   (QQ)      │  │ (Telegram)  │  │ (Discord)   │   │
│  └─────────────┘  └─────────────┘  └─────────────┘   │
├──────────────────────────────────────────────────────┤
│                    Core Engine                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │   Memory    │  │   Skills    │  │    MCP      │   │
│  │   System    │  │   Manager   │  │   Client    │   │
│  └─────────────┘  └─────────────┘  └─────────────┘   │
├──────────────────────────────────────────────────────┤
│                    Tool Layer                         │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐        │
│  │  exec  │ │  read  │ │browser │ │  ...   │        │
│  └────────┘ └────────┘ └────────┘ └────────┘        │
└──────────────────────────────────────────────────────┘
```

### 核心概念

#### 1. Session（会话）

- 每个对话创建一个独立会话
- 会话包含完整上下文
- 支持子会话（sub-agent）

#### 2. Memory（记忆）

- **工作记忆** - 当前会话上下文
- **短期记忆** - `memory/YYYY-MM-DD.md` 日常记录
- **长期记忆** - `MEMORY.md` 重要信息汇总

#### 3. Skill（技能）

- 可安装的扩展包
- 通过 `SKILL.md` 定义
- 放在 `~/.openclaw/skills/` 或工作区

#### 4. Cron（定时任务）

- 一次性提醒
- 周期性任务
- Heartbeat 心跳检查

### 文件结构

```
~/.openclaw/
├── config.yaml           # 主配置
├── skills/               # 全局技能
│   └── my-skill/
│       └── SKILL.md
├── extensions/           # 渠道插件
│   ├── qqbot/
│   ├── telegram/
│   └── discord/
└── workspace/            # 工作区
    ├── AGENTS.md
    ├── SOUL.md
    ├── USER.md
    ├── MEMORY.md
    └── memory/
        └── YYYY-MM-DD.md
```

### 常用命令

```bash
# 启动服务
openclaw gateway start

# 查看状态
openclaw status

# 配置渠道
openclaw configure --section qqbot

# 安装技能
clawhub install <skill-name>
```

---

## 相关工具与资源

### 🔧 开发工具

| 工具 | 用途 |
|------|------|
| Node.js | 运行环境 |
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
