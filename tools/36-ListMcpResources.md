# ListMcpResources 工具提示词

**工具名称**: `ListMcpResources`
**源文件**: `restored-src/src/tools/ListMcpResourcesTool/prompt.ts`

## 提示词内容

```
List available resources from configured MCP servers.
Each returned resource will include all standard MCP resource fields plus a 'server' field indicating which server the resource belongs to.

## Parameters

- `server` (optional): The name of a specific MCP server to get resources from. If not provided, resources from all servers will be returned.

## Usage Examples

List all resources from all servers:
```javascript
listMcpResources()
```

List resources from a specific server:
```javascript
listMcpResources({ server: "myserver" })
```
```
