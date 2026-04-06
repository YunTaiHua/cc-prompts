# RemoteTrigger 工具提示词

**工具名称**: `RemoteTrigger`
**源文件**: `restored-src/src/tools/RemoteTriggerTool/prompt.ts`

## 提示词内容

```
Call the claude.ai remote-trigger API. Use this instead of curl — the OAuth token is added automatically in-process and never exposed.

Actions:
- list: GET /v1/code/triggers
- get: GET /v1/code/triggers/{trigger_id}
- create: POST /v1/code/triggers (requires body)
- update: POST /v1/code/triggers/{trigger_id} (requires body, partial update)
- run: POST /v1/code/triggers/{trigger_id}/run

The response is the raw JSON from the API.
```

## 常量

- `REMOTE_TRIGGER_TOOL_NAME`: `'RemoteTrigger'`
