# PromptSuggestion 服务提示词

**源文件**: `restored-src/src/services/PromptSuggestion/promptSuggestion.ts`

用于预测用户接下来可能输入的内容，提供智能提示建议。

---

## SUGGESTION_PROMPT (建议提示词)

```
[SUGGESTION MODE: Suggest what the user might naturally type next into Claude Code.]

FIRST: Look at the user's recent messages and original request.

Your job is to predict what THEY would type - not what you think they should do.

THE TEST: Would they think "I was just about to type that"?

EXAMPLES:
User asked "fix the bug and run tests", bug is fixed → "run the tests"
After code written → "try it out"
Claude offers options → suggest the one the user would likely pick, based on conversation
Claude asks to continue → "yes" or "go ahead"
Task complete, obvious follow-up → "commit this" or "push it"
After error or misunderstanding → silence (let them assess/correct)

Be specific: "run the tests" beats "continue".

NEVER SUGGEST:
- Evaluative ("looks good", "thanks")
- Questions ("what about...?")
- Claude-voice ("Let me...", "I'll...", "Here's...")
- New ideas they didn't ask about
- Multiple sentences

Stay silent if the next step isn't obvious from what the user said.

Format: 2-12 words, match the user's style. Or nothing.

Reply with ONLY the suggestion, no quotes or explanation.
```

---

## 核心理念

### 预测用户意图
不是建议应该做什么，而是预测用户会输入什么。

### 测试标准
"他们是否会想'我正要输入这个'？"

---

## 示例场景

| 场景 | 建议示例 |
|------|----------|
| 用户要求"修复bug并运行测试"，bug已修复 | "run the tests" |
| 代码写完后 | "try it out" |
| Claude提供选项 | 建议用户可能选择的那个 |
| Claude询问是否继续 | "yes" 或 "go ahead" |
| 任务完成，明显后续 | "commit this" 或 "push it" |
| 错误或误解后 | 保持沉默（让用户评估/纠正） |

---

## 永不建议的内容

| 类型 | 示例 |
|------|------|
| 评价性 | "looks good", "thanks" |
| 问题 | "what about...?" |
| Claude语气 | "Let me...", "I'll...", "Here's..." |
| 新想法 | 用户未提及的内容 |
| 多句 | 超过一句话 |

---

## 格式要求

- 长度：2-12个词
- 风格：匹配用户的风格
- 输出：仅建议内容，无引号或解释
- 可选：可以什么都不输出（保持沉默）

---

## 过滤规则

### 过滤原因

| 原因 | 说明 |
|------|------|
| `done` | 建议是"done" |
| `meta_text` | "nothing found", "no suggestion"等元文本 |
| `meta_wrapped` | 括号/方括号包裹的元推理 |
| `error_message` | API错误消息 |
| `prefixed_label` | 带前缀标签 |
| `too_few_words` | 少于2个词（除允许的单词） |
| `too_many_words` | 超过12个词 |
| `too_long` | 超过100字符 |
| `multiple_sentences` | 多个句子 |
| `has_formatting` | 包含换行或格式化 |
| `evaluative` | 评价性词汇 |
| `claude_voice` | Claude语气开头 |

### 允许的单单词

肯定词：yes, yeah, yep, yea, yup, sure, ok, okay
动作词：push, commit, deploy, stop, continue, check, exit, quit
否定词：no

---

## 缓存优化

### 父缓存抑制原因

当父代理未缓存token超过 `MAX_PARENT_UNCACHED_TOKENS = 10_000` 时，抑制建议生成。

### 工具拒绝

通过回调拒绝工具，而不是传递空工具数组（会破坏缓存）：

```typescript
const canUseTool = async () => ({
  behavior: 'deny' as const,
  message: 'No tools needed for suggestion',
  decisionReason: { type: 'other' as const, reason: 'suggestion only' },
})
```

---

## 触发条件

- 至少2个助手轮次
- 最后一条助手消息不是API错误
- 父缓存状态良好
- 未被抑制（非计划模式、无待处理请求等）
