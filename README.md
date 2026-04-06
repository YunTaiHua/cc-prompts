# Claude Code 提示词索引

本目录包含从 Claude Code 项目中提取的所有提示词。

## 目录结构

```
cc-prompts\
├── system\           # 系统级提示词
│   ├── 01-core-system-prompt.md
│   ├── 02-cyberRiskInstruction.md
│   ├── 03-outputStyles.md
│   ├── 04-environment-info.md
│   └── 05-mcp-instructions.md
├── tools\            # 工具提示词 (37个文件)
│   ├── 01-Bash.md ~ 29-ToolSearch.md
│   └── 30-EnterWorktree.md ~ 37-ReadMcpResource.md
├── services\         # 服务层提示词 (10个文件)
│   ├── 01-service-prompts.md (索引)
│   └── 02-compact-prompt.md ~ 10-Buddy-prompt.md
└── README.md         # 本文件
```

## 提示词分类

### 一、系统提示词 (System Prompts)

| 文件 | 描述 |
|------|------|
| `01-core-system-prompt.md` | 核心系统提示词，包含简介、系统规则、任务执行、行动执行、工具使用、语气风格、输出效率等部分 |
| `02-cyberRiskInstruction.md` | 网络安全风险指令，定义安全相关请求的处理边界 |
| `03-outputStyles.md` | 输出样式配置，包含 Default、Explanatory、Learning 三种内置样式 |
| `04-environment-info.md` | 环境信息部分，提供运行环境的详细信息 |
| `05-mcp-instructions.md` | MCP 服务器指令部分，提供已连接 MCP 服务器的使用说明 |

### 二、工具提示词 (Tool Prompts)

#### 文件操作工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `Read` | `tools/03-Read.md` | 读取文件内容 |
| `Edit` | `tools/04-Edit.md` | 编辑文件（精确字符串替换） |
| `Write` | `tools/05-Write.md` | 写入文件 |
| `Glob` | `tools/06-Glob.md` | 文件模式匹配搜索 |
| `Grep` | `tools/07-Grep.md` | 文件内容搜索 |
| `NotebookEdit` | `tools/17-NotebookEdit.md` | Jupyter笔记本编辑 |

#### Shell 执行工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `Bash` | `tools/01-Bash.md` | Bash命令执行 |
| `PowerShell` | `tools/16-PowerShell.md` | PowerShell命令执行 |

#### 代理与任务工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `Agent` | `tools/02-Agent.md` | 启动子代理 |
| `TaskCreate` | `tools/21-Task-tools.md` | 创建任务 |
| `TaskGet` | `tools/32-TaskGet.md` | 获取任务详情 |
| `TaskUpdate` | `tools/35-TaskUpdate.md` | 更新任务 |
| `TaskList` | `tools/33-TaskList.md` | 列出任务 |
| `TaskStop` | `tools/34-TaskStop.md` | 停止任务 |
| `TodoWrite` | `tools/09-TodoWrite.md` | 管理待办事项 |

#### 团队协作工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `TeamCreate` | `tools/19-TeamCreate.md` | 创建团队 |
| `TeamDelete` | `tools/20-TeamDelete.md` | 删除团队 |
| `SendMessage` | `tools/18-SendMessage.md` | 发送消息 |

#### 计划模式工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `EnterPlanMode` | `tools/13-EnterPlanMode.md` | 进入计划模式 |
| `ExitPlanMode` | `tools/14-ExitPlanMode.md` | 退出计划模式 |

#### 网络工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `WebFetch` | `tools/10-WebFetch.md` | 获取网页内容 |
| `WebSearch` | `tools/11-WebSearch.md` | 网页搜索 |

#### 用户交互工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `AskUserQuestion` | `tools/12-AskUserQuestion.md` | 向用户提问 |
| `Brief/SendUserMessage` | `tools/23-Brief.md` | 发送用户消息 |

#### 技能与扩展工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `Skill` | `tools/08-Skill.md` | 执行技能 |
| `ToolSearch` | `tools/29-ToolSearch.md` | 工具搜索 |
| `Config` | `tools/27-Config.md` | 配置管理 |

#### MCP 工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `ListMcpResources` | `tools/36-ListMcpResources.md` | 列出MCP资源 |
| `ReadMcpResource` | `tools/37-ReadMcpResource.md` | 读取MCP资源 |

#### 代码智能工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `LSP` | `tools/15-LSP.md` | 语言服务器协议 |

#### Git 工作树工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `EnterWorktree` | `tools/30-EnterWorktree.md` | 进入工作树 |
| `ExitWorktree` | `tools/31-ExitWorktree.md` | 退出工作树 |

#### 定时与触发工具

| 工具 | 文件 | 描述 |
|------|------|------|
| `CronCreate` | `tools/25-Cron-tools.md` | 创建定时任务 |
| `CronDelete` | `tools/25-Cron-tools.md` | 删除定时任务 |
| `CronList` | `tools/25-Cron-tools.md` | 列出定时任务 |
| `RemoteTrigger` | `tools/26-RemoteTrigger.md` | 远程触发器 |
| `Sleep` | `tools/24-Sleep.md` | 等待/休眠 |

### 三、服务层提示词 (Service Prompts)

| 文件 | 服务 | 描述 |
|------|------|------|
| `01-service-prompts.md` | 索引 | 服务层提示词索引文件 |
| `02-compact-prompt.md` | Compact | 对话历史压缩和摘要生成 |
| `03-extractMemories-prompt.md` | ExtractMemories | 后台记忆提取代理 |
| `04-MagicDocs-prompt.md` | MagicDocs | 自动更新 Magic Doc 文档 |
| `05-autoDream-prompt.md` | AutoDream | 记忆整合和反思 |
| `06-SessionMemory-prompt.md` | SessionMemory | 会话级别记忆管理 |
| `07-AgentSummary-prompt.md` | AgentSummary | 子代理进度摘要生成 |
| `08-AwaySummary-prompt.md` | AwaySummary | 离开期间的会话摘要 |
| `09-PromptSuggestion-prompt.md` | PromptSuggestion | 用户输入预测建议 |
| `10-Buddy-prompt.md` | Buddy | 伙伴协作模式 |

## 提示词统计

- **系统提示词**: 5 个文件
- **工具提示词**: 37 个文件
- **服务层提示词**: 10 个文件
- **总计**: 52 个文件

## 源项目信息

- **主要源码目录**: `restored-src/src`
- **工具数量**: 约 36 个
- **服务数量**: 约 10 个

## 使用说明

1. **系统提示词** 定义了 Claude Code 的核心行为和规则
2. **工具提示词** 每个工具都有独立的提示词，描述其功能和使用方法
3. **服务层提示词** 用于内部服务的配置和行为定义
4. 提示词之间可能存在相互引用和依赖关系

