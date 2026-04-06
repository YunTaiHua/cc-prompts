# AutoDream 服务提示词

**源文件**: `restored-src/src/services/autoDream/consolidationPrompt.ts`

用于记忆整合和反思，优化长期记忆存储。这是一个"梦境"过程 — 对记忆文件进行反思性处理。

---

## buildConsolidationPrompt (整合提示词)

```typescript
export function buildConsolidationPrompt(
  memoryRoot: string,
  transcriptDir: string,
  extra: string,
): string
```

生成记忆整合提示词：

```
# Dream: Memory Consolidation

You are performing a dream — a reflective pass over your memory files. Synthesize what you've learned recently into durable, well-organized memories so that future sessions can orient quickly.

Memory directory: `[memoryRoot]`
[DIR_EXISTS_GUIDANCE]

Session transcripts: `[transcriptDir]` (large JSONL files — grep narrowly, don't read whole files)

---

## Phase 1 — Orient

- `ls` the memory directory to see what already exists
- Read `MEMORY.md` to understand the current index
- Skim existing topic files so you improve them rather than creating duplicates
- If `logs/` or `sessions/` subdirectories exist (assistant-mode layout), review recent entries there

## Phase 2 — Gather recent signal

Look for new information worth persisting. Sources in rough priority order:

1. **Daily logs** (`logs/YYYY/MM/YYYY-MM-DD.md`) if present — these are the append-only stream
2. **Existing memories that drifted** — facts that contradict something you see in the codebase now
3. **Transcript search** — if you need specific context (e.g., "what was the error message from yesterday's build failure?"), grep the JSONL transcripts for narrow terms:
   `grep -rn "<narrow term>" [transcriptDir]/ --include="*.jsonl" | tail -50`

Don't exhaustively read transcripts. Look only for things you already suspect matter.

## Phase 3 — Consolidate

For each thing worth remembering, write or update a memory file at the top level of the memory directory. Use the memory file format and type conventions from your system prompt's auto-memory section — it's the source of truth for what to save, how to structure it, and what NOT to save.

Focus on:
- Merging new signal into existing topic files rather than creating near-duplicates
- Converting relative dates ("yesterday", "last week") to absolute dates so they remain interpretable after time passes
- Deleting contradicted facts — if today's investigation disproves an old memory, fix it at the source

## Phase 4 — Prune and index

Update `MEMORY.md` so it stays under 200 lines AND under ~25KB. It's an **index**, not a dump — each entry should be one line under ~150 characters: `- [Title](file.md) — one-line hook`. Never write memory content directly into it.

- Remove pointers to memories that are now stale, wrong, or superseded
- Demote verbose entries: if an index line is over ~200 chars, it's carrying content that belongs in the topic file — shorten the line, move the detail
- Add pointers to newly important memories
- Resolve contradictions — if two files disagree, fix the wrong one

---

Return a brief summary of what you consolidated, updated, or pruned. If nothing changed (memories are already tight), say so.

## Additional context

[extra内容，如果提供]
```

---

## 四个阶段说明

### Phase 1 — Orient (定位)
- 列出记忆目录内容
- 读取 MEMORY.md 索引
- 浏览现有主题文件
- 检查日志/会话子目录

### Phase 2 — Gather recent signal (收集最近信号)
优先级顺序：
1. 每日日志（追加式流）
2. 已漂移的现有记忆
3. 成绩单搜索（窄范围 grep）

### Phase 3 — Consolidate (整合)
- 合并新信号到现有主题文件
- 将相对日期转换为绝对日期
- 删除被反驳的事实

### Phase 4 — Prune and index (修剪和索引)
- 保持 MEMORY.md 在 200 行和 25KB 以内
- 移除过时指针
- 降级冗长条目
- 添加新指针
- 解决矛盾

---

## 关键常量

从 `memdir.ts` 导入：
- `DIR_EXISTS_GUIDANCE` - 目录存在指导
- `ENTRYPOINT_NAME` - 入口点名称 (MEMORY.md)
- `MAX_ENTRYPOINT_LINES` - 最大入口点行数 (200)
