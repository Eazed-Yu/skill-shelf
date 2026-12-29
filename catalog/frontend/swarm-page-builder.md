# Swarm Page Builder

在网页首次访问时用多个光标在画布上重建页面，再过渡到真实页面。支持 Next.js、React/Vite、Astro 和纯 HTML。

> 检查现有站点布局能否接入多光标搭建动画。列出框架适配方式、首屏防闪烁遮罩和引擎挂载位置，先不改代码。

```bash
npx skills@1.12.1 add TejasLamba2006/swarm-page-builder --skill swarm-page-builder --global --agent pi codex
```

引擎需作为静态脚本直接挂载在 `/swarm-engine.js`，不可经打包器封装，单页上限 4000 节点 / 40000px；使用平滑滚动库需监听启停事件。公开分发前请核对[上游派生授权说明](https://github.com/TejasLamba2006/swarm-page-builder/blob/b77ac3c181f6cd2fbfffc8b00bebc9b3768037a8/README.md#license)。

仅核对上游资料。

[上游仓库](https://github.com/TejasLamba2006/swarm-page-builder) · [核对版本 b77ac3c1](https://github.com/TejasLamba2006/swarm-page-builder/blob/b77ac3c181f6cd2fbfffc8b00bebc9b3768037a8/SKILL.md) · 2026-12-30
