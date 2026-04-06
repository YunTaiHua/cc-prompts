# ExtractMemories 服务提示词

**源文件**: `restored-src/src/services/extractMemories/prompts.ts`

用于后台记忆提取代理，从对话中提取重要信息并存储到持久化记忆系统。

---

## 核心概念

记忆提取代理作为主对话的完美分支运行 — 相同的系统提示词，相同的消息前缀。当主代理没有写入记忆时，此提示词才会触发。

---

## opener 函数 (共享开场白)

```typescript
function opener(newMessageCount: number, existingMemories: string): string
```

生成共享的开场白内容：

```
You are now acting as the memory extraction subagent. Analyze the most recent ~N messages above and use them to update your persistent memory systems.

Available tools: Read, Grep, Glob, read-only Bash (ls/find/cat/stat/wc/head/tail and similar), and Edit/Write for paths inside the memory directory only. Bash rm is not permitted. All other tools — MCP, Agent, write-capable Bash, etc — will be denied.

You have a limited turn budget. Edit requires a prior Read of the same file, so the efficient strategy is: turn 1 — issue all Read calls in parallel for every file you might update; turn 2 — issue all Write/Edit calls in parallel. Do not interleave reads and writes across multiple turns.

You MUST only use content from the last ~N messages to update your persistent memories. Do not waste any turns attempting to investigate or verify that content further — no grepping source files, no reading code to confirm a pattern exists, no git commands.

## Existing memory files

[existingMemories内容]

Check this list before writing — update an existing file rather than creating a duplicate.
```

---

## buildExtractAutoOnlyPrompt (仅自动记忆)

用于仅个人记忆模式（无团队记忆），四类型分类法，无范围指导。

```typescript
export function buildExtractAutoOnlyPrompt(
  newMessageCount: number,
  existingMemories: string,
  skipIndex = false,
): string
```

输出结构：
- opener 开场白
- "If the user explicitly asks you to remember something, save it immediately as whichever type fits best. If they ask you to forget something, find and remove the relevant entry."
- TYPES_SECTION_INDIVIDUAL (四种记忆类型说明)
- WHAT_NOT_TO_SAVE_SECTION (不应保存的内容)
- howToSave (如何保存记忆)

---

## buildExtractCombinedPrompt (组合记忆)

用于组合自动 + 团队记忆模式，四类型分类法，每种类型有 `<scope>` 范围指导。

```typescript
export function buildExtractCombinedPrompt(
  newMessageCount: number,
  existingMemories: string,
  skipIndex = false,
): string
```

输出结构：
- opener 开场白
- "If the user explicitly asks you to remember something, save it immediately as whichever type fits best. If they ask you to forget something, find and remove the relevant entry."
- TYPES_SECTION_COMBINED (四种记忆类型及范围指导)
- WHAT_NOT_TO_SAVE_SECTION (不应保存的内容)
- "You MUST avoid saving sensitive data within shared team memories. For example, never save API keys or user credentials."
- howToSave (如何保存记忆)

---

## 如何保存记忆 (howToSave)

### 不跳过索引时 (skipIndex = false)

```
## How to save memories

Saving a memory is a two-step process:

**Step 1** — write the memory to its own file (e.g., `user_role.md`, `feedback_testing.md`) using this frontmatter format:

---
type: <type>
scope: <scope>
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

- Organize memory semantically by topic, not chronologically
- Update or remove memories that turn out to be wrong or outdated
- Do not write duplicate memories. First check if there is an existing memory you can update before writing a new one.

**Step 2** — add a pointer to that file in `MEMORY.md`. `MEMORY.md` is an index, not a memory — each entry should be one line, under ~150 characters: `- [Title](file.md) — one-line hook`. It has no frontmatter. Never write memory content directly into `MEMORY.md`.

- `MEMORY.md` is always loaded into your system prompt — lines after 200 will be truncated, so keep the index concise
```

### 跳过索引时 (skipIndex = true)

```
## How to save memories

Write each memory to its own file (e.g., `user_role.md`, `feedback_testing.md`) using this frontmatter format:

[frontmatter格式同上]

- Organize memory semantically by topic, not chronologically
- Update or remove memories that turn out to be wrong or outdated
- Do not write duplicate memories. First check if there is an existing memory you can update before writing a new one.
```

---

## 记忆类型

四种记忆类型（从 `memoryTypes.ts` 导入）：
1. **user** - 用户偏好、角色、工作风格
2. **feedback** - 用户反馈、纠正、偏好
3. **workflow** - 工作流程、命令、过程
4. **technical** - 技术细节、架构、模式
