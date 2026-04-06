# AgentSummary 服务提示词

**源文件**: `restored-src/src/services/AgentSummary/agentSummary.ts`

用于协调器模式子代理的周期性后台摘要生成。每约30秒分支子代理对话生成1-2句进度摘要。

---

## buildSummaryPrompt (摘要提示词)

```typescript
function buildSummaryPrompt(previousSummary: string | null): string
```

```
Describe your most recent action in 3-5 words using present tense (-ing). Name the file or function, not the branch. Do not use tools.

Previous: "[previousSummary]" — say something NEW.

Good: "Reading runAgent.ts"
Good: "Fixing null check in validate.ts"
Good: "Running auth module tests"
Good: "Adding retry logic to fetchUser"

Bad (past tense): "Analyzed the branch diff"
Bad (too vague): "Investigating the issue"
Bad (too long): "Reviewing full branch diff and AgentTool.tsx integration"
Bad (branch name): "Analyzed adam/background-summary branch diff"
```

如果没有之前的摘要，则省略 "Previous" 行。

---

## 关键特性

### 摘要间隔
- `SUMMARY_INTERVAL_MS = 30_000` (30秒)

### 缓存共享
使用与父代理相同的 `CacheSafeParams` 来共享提示词缓存。工具保留在请求中以匹配缓存键，但通过 `canUseTool` 回调拒绝。

### 工具拒绝
```typescript
const canUseTool = async () => ({
  behavior: 'deny' as const,
  message: 'No tools needed for summary',
  decisionReason: { type: 'other' as const, reason: 'summary only' },
})
```

### 消息窗口
需要至少3条消息才会生成摘要。

---

## 摘要要求

| 要求 | 说明 |
|------|------|
| 长度 | 3-5个词 |
| 时态 | 现在进行时 (-ing) |
| 内容 | 文件名或函数名，不是分支名 |
| 工具 | 不使用任何工具 |

---

## 好的示例 vs 坏的示例

### 好的示例
- "Reading runAgent.ts"
- "Fixing null check in validate.ts"
- "Running auth module tests"
- "Adding retry logic to fetchUser"

### 坏的示例
- 过去时: "Analyzed the branch diff"
- 太模糊: "Investigating the issue"
- 太长: "Reviewing full branch diff and AgentTool.tsx integration"
- 分支名: "Analyzed adam/background-summary branch diff"
