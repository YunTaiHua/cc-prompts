# AwaySummary 服务提示词

**源文件**: `restored-src/src/services/awaySummary.ts`

用于生成"离开期间"的会话摘要，当用户离开后返回时显示简短的会话回顾。

---

## buildAwaySummaryPrompt (离开摘要提示词)

```typescript
function buildAwaySummaryPrompt(memory: string | null): string
```

```
Session memory (broader context):
[memory内容]

The user stepped away and is coming back. Write exactly 1-3 short sentences. Start by stating the high-level task — what they are building or debugging, not implementation details. Next: the concrete next step. Skip status reports and commit recaps.
```

如果没有会话记忆，则省略 "Session memory" 部分。

---

## 关键常量

| 常量 | 值 | 说明 |
|------|-----|------|
| `RECENT_MESSAGE_WINDOW` | 30 | 最近消息窗口大小 |

---

## 摘要要求

| 要求 | 说明 |
|------|------|
| 长度 | 恰好1-3个短句 |
| 开头 | 高层任务（构建/调试什么） |
| 接着 | 具体的下一步 |
| 跳过 | 状态报告和提交回顾 |

---

## 实现细节

### 消息截断
只使用最近30条消息（约15次交换），避免大型会话的"prompt too long"错误。

### 模型选择
使用 `getSmallFastModel()` 进行快速摘要生成。

### 思考配置
禁用思考模式：`thinkingConfig: { type: 'disabled' }`

### 缓存
跳过缓存写入：`skipCacheWrite: true`

---

## 使用场景

当用户离开终端一段时间后返回，显示一个简短的"while you were away"卡片，帮助用户快速恢复上下文。

示例输出：
- "Building the authentication module. Next: implement the password reset flow."
- "Debugging the database connection issue. Next: check the connection pool settings."
