# MCP 服务器指令部分 (MCP Server Instructions)

**源文件**: `restored-src/src/constants/prompts.ts`

提供已连接 MCP 服务器的使用说明。

---

## getMcpInstructions

```typescript
function getMcpInstructions(mcpClients: MCPServerConnection[]): string | null
```

当有 MCP 服务器提供指令时，生成以下格式的系统提示词：

```
# MCP Server Instructions

The following MCP servers have provided instructions for how to use their tools and resources:

## [server1_name]
[server1_instructions]

## [server2_name]
[server2_instructions]
```

---

## 条件说明

- 仅处理 `type === 'connected'` 的客户端
- 仅包含有 `instructions` 字段的客户端
- 如果没有符合条件的客户端，返回 `null`

---

## MCP 指令增量更新

当 `isMcpInstructionsDeltaEnabled()` 为 true 时，指令通过持久化的 `mcp_instructions_delta` 附件宣布，而不是每轮重新计算。

这样做的好处：
- 避免在 MCP 连接/断开时破坏提示词缓存
- 减少不必要的重新计算

---

## 使用场景

MCP 服务器可以通过 `instructions` 字段提供：
- 工具使用说明
- 资源访问指南
- 特定服务器的最佳实践

示例 MCP 服务器指令：
- GitHub MCP: 如何创建 PR、管理 issue
- Slack MCP: 如何发送消息、处理线程
- Database MCP: 如何查询、修改数据
