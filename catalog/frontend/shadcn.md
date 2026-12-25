# shadcn

用项目现有的 shadcn/ui 组件搭建表单、菜单和弹窗。

> 参照邀请表单，统一角色编辑弹窗的字段分组和校验提示。保留主题和权限逻辑。

```bash
npx skills@1.12.1 add shadcn-ui/ui --skill shadcn --global --agent pi codex
```

先核对目标应用的组件配置。上游可能调用 `shadcn@latest`，与[项目锁定的 CLI 版本](https://github.com/shadcn-ui/ui/issues/12036)冲突。[shadcn MCP](https://ui.shadcn.com/docs/mcp) 需单独配置。

[AdonisJS Starter Kit #38](https://github.com/enzopita/adonisjs-starter-kit/pull/38) 将七个表单统一改用 `FieldGroup`。

[上游仓库](https://github.com/shadcn-ui/ui) · [核对版本 7d685c2b](https://github.com/shadcn-ui/ui/blob/7d685c2bd1f478c9227ccf762c5724d98d15bbcd/skills/shadcn/SKILL.md) · 2026-12-26
