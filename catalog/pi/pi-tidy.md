# pi-tidy

将 Pi 对话中的工具调用和单轮执行折叠为可点击展开的摘要行，同时保留编辑 Diff、报错和后台任务可见。

> 安装后运行 `/tidy settings` 调整折叠方式和边框样式，或用 `/tidy turn` 展开/收起上一轮工具调用。

```bash
pi install npm:pi-tidy
```

需要 Node ≥ 22 和 Pi ≥ 1.1.0；Bash 语法高亮、输出行数预算和写入预览需 Pi ≥ 1.3.0。图标显示依赖 Nerd Font，且会按设计忽略 Pi 原生的 `hideThinkingBlock` 设置。

已核对本地安装包：`pi-tidy:src` 对应扩展入口 `./src/index.ts`。安装时使用上面的 npm 包名，不带冒号后缀。

[上游仓库](https://github.com/Andy8647/pi-tidy) · [核对版本 v0.15.1](https://github.com/Andy8647/pi-tidy/tree/v0.15.1) · 2026-12-30
