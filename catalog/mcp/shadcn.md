# shadcn MCP

让 Agent 搜索 shadcn/ui 组件、查看源码和用法示例，并获取安装命令。可搭配 [shadcn Skill](../frontend/shadcn.md) 使用。

> 在 @shadcn 中查找带搜索框的 Combobox 示例，列出依赖和安装命令，先不要修改项目。

在支持本地 stdio 的 MCP 客户端中配置以下启动命令（以 `mcpServers` 格式为例）：

```json
{
  "mcpServers": {
    "shadcn": {
      "command": "npx",
      "args": ["shadcn@latest", "mcp"]
    }
  }
}
```

需要 Node.js 和 npx。使用自定义组件源时，在项目的 `components.json` 中配置 `registries`，并从项目根目录启动服务。

仅核对上游资料。

[官方文档](https://ui.shadcn.com/docs/mcp) · [上游仓库](https://github.com/shadcn-ui/ui) · [npm 版本 4.24.1](https://www.npmjs.com/package/shadcn/v/4.24.1) · 2027-01-01
