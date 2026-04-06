# 环境信息部分 (Environment Info)

**源文件**: `restored-src/src/constants/prompts.ts`

提供运行环境的详细信息。

---

## computeEnvInfo (完整环境信息)

```typescript
export async function computeEnvInfo(
  modelId: string,
  additionalWorkingDirectories?: string[],
): Promise<string>
```

输出格式：
```
Here is useful information about the environment you are running in:
<env>
Working directory: [cwd]
Is directory a git repo: [Yes/No]
[Additional working directories: ...]
Platform: [platform]
Shell: [shell]
OS Version: [unameSR]
</env>
[Model description]
[Knowledge cutoff message]
```

---

## computeSimpleEnvInfo (简化环境信息)

```typescript
export async function computeSimpleEnvInfo(
  modelId: string,
  additionalWorkingDirectories?: string[],
): Promise<string>
```

输出格式：
```
# Environment
You have been invoked in the following environment:
 - Primary working directory: [cwd]
 - [This is a git worktree — an isolated copy of the repository...]
 - Is a git repository: [Yes/No]
 - [Additional working directories: ...]
 - Platform: [platform]
 - Shell: [shellName]
 - OS Version: [unameSR]
 - [Model description]
 - [Knowledge cutoff]
 - [Model family info]
 - [Claude Code availability info]
 - [Fast mode info]
```

---

## 环境信息字段

| 字段 | 说明 |
|------|------|
| Working directory | 当前工作目录 |
| Is a git repository | 是否为 Git 仓库 |
| Platform | 平台 (darwin, linux, win32) |
| Shell | Shell 类型 (zsh, bash, etc.) |
| OS Version | 操作系统版本 |
| Model | 当前模型名称和 ID |
| Knowledge cutoff | 知识截止日期 |

---

## 知识截止日期 (Knowledge Cutoff)

| 模型 | 截止日期 |
|------|----------|
| claude-sonnet-4-6 | August 2025 |
| claude-opus-4-6 | May 2025 |
| claude-opus-4-5 | May 2025 |
| claude-haiku-4 | February 2025 |
| claude-opus-4 | January 2025 |
| claude-sonnet-4 | January 2025 |

---

## Worktree 特殊说明

如果在 git worktree 中运行，会添加：
```
This is a git worktree — an isolated copy of the repository. Run all commands from this directory. Do NOT `cd` to the original repository root.
```

---

## Undercover 模式

在 Undercover 模式下，所有模型名称/ID 引用都会被移除，防止内部信息泄露到公共提交/PR 中。

---

## Shell 信息

| 平台 | Shell 信息格式 |
|------|---------------|
| win32 | `Shell: [shellName] (use Unix shell syntax, not Windows — e.g., /dev/null not NUL, forward slashes in paths)` |
| 其他 | `Shell: [shellName]` |

---

## 模型家族信息

```
The most recent Claude model family is Claude 4.5/4.6. Model IDs — Opus 4.6: 'claude-opus-4-6', Sonnet 4.6: 'claude-sonnet-4-6', Haiku 4.5: 'claude-haiku-4-5-20251001'. When building AI applications, default to the latest and most capable Claude models.
```

---

## Claude Code 可用性

```
Claude Code is available as a CLI in the terminal, desktop app (Mac/Windows), web app (claude.ai/code), and IDE extensions (VS Code, JetBrains).
```

---

## Fast Mode 说明

```
Fast mode for Claude Code uses the same [FRONTIER_MODEL_NAME] model with faster output. It does NOT switch to a different model. It can be toggled with /fast.
```
