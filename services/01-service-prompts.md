# 服务层提示词索引

本目录包含 Claude Code 服务层的详细提示词文档。

---

## 文件列表

| 文件 | 服务 | 说明 |
|------|------|------|
| 02-compact-prompt.md | Compact | 对话历史压缩和摘要生成 |
| 03-extractMemories-prompt.md | ExtractMemories | 后台记忆提取代理 |
| 04-MagicDocs-prompt.md | MagicDocs | 自动更新 Magic Doc 文档 |
| 05-autoDream-prompt.md | AutoDream | 记忆整合和反思 |
| 06-SessionMemory-prompt.md | SessionMemory | 会话级别记忆管理 |
| 07-AgentSummary-prompt.md | AgentSummary | 子代理进度摘要生成 |
| 08-AwaySummary-prompt.md | AwaySummary | 离开期间的会话摘要 |
| 09-PromptSuggestion-prompt.md | PromptSuggestion | 用户输入预测建议 |
| 10-Buddy-prompt.md | Buddy | 伙伴协作模式 |

---

## 服务概览

### Compact (压缩)
用于对话历史压缩和摘要生成，节省上下文空间。支持完整压缩、部分压缩和向上压缩三种模式。

### ExtractMemories (记忆提取)
后台记忆提取代理，从对话中提取重要信息并存储到持久化记忆系统。支持个人记忆和团队记忆。

### MagicDocs (魔法文档)
自动更新 Magic Doc 文档，基于对话中的新学习内容更新文档。遵循简洁、高信号的文档哲学。

### AutoDream (自动梦境)
记忆整合和反思服务，优化长期记忆存储。包含四个阶段：定位、收集、整合、修剪和索引。

### SessionMemory (会话记忆)
会话级别的记忆管理，维护结构化的会话笔记。包含多个预定义章节如任务规范、文件和函数、错误和纠正等。

### AgentSummary (代理摘要)
协调器模式子代理的周期性后台摘要生成。每约30秒生成1-2句进度摘要。

### AwaySummary (离开摘要)
生成"离开期间"的会话摘要，当用户离开后返回时显示简短的会话回顾。

### PromptSuggestion (提示建议)
预测用户接下来可能输入的内容，提供智能提示建议。基于用户意图而非应该做什么。

### Buddy (伙伴)
伙伴协作模式，管理小型伙伴（companion）的交互。伙伴是独立的观察者，有自己的个性和回应方式。

---

## 相关文件

| 文件 | 说明 |
|------|------|
| `restored-src/src/services/api/promptCacheBreakDetection.ts` | 提示词缓存破坏检测 |
| `restored-src/src/constants/systemPromptSections.ts` | 系统提示词分段管理 |
| `restored-src/src/constants/cyberRiskInstruction.ts` | 网络安全风险指令 |
| `restored-src/src/constants/outputStyles.ts` | 输出样式配置 |
