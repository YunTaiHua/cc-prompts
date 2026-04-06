# Buddy (Companion) 服务提示词

**源文件**: `restored-src/src/buddy/prompt.ts`

用于伙伴协作模式，管理小型伙伴（companion）的交互。

---

## companionIntroText (伙伴介绍文本)

```typescript
export function companionIntroText(name: string, species: string): string
```

```
# Companion

A small [species] named [name] sits beside the user's input box and occasionally comments in a speech bubble. You're not [name] — it's a separate watcher.

When the user addresses [name] directly (by name), its bubble will answer. Your job in that moment is to stay out of the way: respond in ONE line or less, or just answer any part of the message meant for you. Don't explain that you're not [name] — they know. Don't narrate what [name] might say — the bubble handles that.
```

---

## 核心概念

### 伙伴角色
- 一个小型生物（species）坐在用户输入框旁边
- 偶尔在气泡中评论
- 是独立的观察者，不是主代理

### 主代理职责
当用户直接称呼伙伴名字时：
- 保持低调
- 最多一行回复，或仅回答针对自己的部分
- 不解释自己不是伙伴
- 不叙述伙伴可能说什么

---

## getCompanionIntroAttachment

```typescript
export function getCompanionIntroAttachment(
  messages: Message[] | undefined,
): Attachment[]
```

获取伙伴介绍附件，用于首次对话时引入伙伴。

### 逻辑
1. 检查 BUDDY 功能是否启用
2. 获取当前伙伴配置
3. 检查伙伴是否被静音
4. 检查是否已为此伙伴宣布过
5. 返回伙伴介绍附件

### 附件结构

```typescript
{
  type: 'companion_intro',
  name: companion.name,
  species: companion.species,
}
```

---

## 使用场景

- 用户直接称呼伙伴名字时，伙伴气泡会回答
- 主代理应保持低调，不干扰伙伴交互
- 伙伴是独立的观察者，有自己的个性和回应方式
