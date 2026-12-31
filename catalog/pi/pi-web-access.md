# pi-web-access

为 Pi 提供联网搜索、网页与 PDF 正文提取、GitHub 仓库本地克隆，以及 YouTube 和本地视频解析能力。

> 搜一下这个库最新版本对 Node 版本的破坏性变更，并抓取对应 Release Notes 核对迁移步骤。

```bash
pi install npm:pi-web-access
```

需要 Node ≥ 22.19.0。默认通过 Exa MCP 或 Pi 的 Codex 登录即可零配置搜索，接入其他搜索引擎需在 `~/.pi/agent/web-search.json` 配置 API Key；远程托管抓页服务需显式开启 `fetchRouting.allowRemoteHostedProviders`。也支持通过 `pi-web-access-mcp` 作为本地 MCP 服务供其他 Agent 调用。

已核对本地安装包：`pi-web-access:dist` 对应扩展入口 `./dist`。安装时使用上面的 npm 包名，不带冒号后缀。

[上游仓库](https://github.com/nicobailon/pi-web-access) · [核对版本 v0.49.0](https://github.com/nicobailon/pi-web-access/tree/v0.49.0) · 2026-12-30
