# Cloudflare API

通过 Cloudflare 官方远程 MCP 服务调用 Cloudflare API，在授权范围内查询或管理 DNS 记录、Workers 等资源。

> 示例请求：列出 example.com 的 A 和 CNAME 记录，按主机名排序，标出是否开启代理。只读，不做任何修改。

在支持远程 HTTP 和 OAuth 的 MCP 客户端中添加 `https://mcp.cloudflare.com/mcp`。使用 `mcpServers` 格式的客户端可合并以下配置：

```json
{
  "mcpServers": {
    "cloudflare-api": {
      "type": "http",
      "url": "https://mcp.cloudflare.com/mcp"
    }
  }
}
```

首次连接时，按浏览器提示登录 Cloudflare 并授权。仅查询 DNS 时，只授予目标区域所需的读取权限。

案例：仅核对上游资料，未登录账号执行示例。

[上游仓库](https://github.com/cloudflare/mcp) · [接入说明快照](https://github.com/cloudflare/mcp/blob/616f5db42c1cb2eecf39d5d3abcbd20541346ca6/README.md) · 2027-01-01
