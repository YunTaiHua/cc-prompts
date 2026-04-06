# ReadMcpResource 工具提示词

**工具名称**: `ReadMcpResource`
**源文件**: `restored-src/src/tools/ReadMcpResourceTool/prompt.ts`

## 提示词内容

```
Reads a specific resource from an MCP server, identified by server name and resource URI.

## Parameters

- `server` (required): The name of the MCP server from which to read the resource
- `uri` (required): The URI of the resource to read

## Usage Example

```javascript
readMcpResource({ server: "myserver", uri: "my-resource-uri" })
```

## Related Tool

- `ListMcpResources` - List available resources and their URIs
```
