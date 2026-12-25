# shadcn

[上游仓库](https://github.com/shadcn-ui/ui) · [核对版本 7d685c2b](https://github.com/shadcn-ui/ui/blob/7d685c2bd1f478c9227ccf762c5724d98d15bbcd/skills/shadcn/SKILL.md) · 2026-12-26

适合已选用 shadcn/ui 的项目，通过已有组件实现表单、下拉菜单、弹窗和数据表格。

## 适用边界

先确定目标应用目录、组件别名和所用的基础组件库。在多应用仓库里，根目录配置可能与目标应用不同。已有其他成熟组件库时，无需为使用这个 Skill 更换组件库。

Skill 提供组合规则，[官方 MCP](https://ui.shadcn.com/docs/mcp) 可以检索注册表和示例。安装 Skill 与启用 MCP 是两个独立操作。上游文件包含内联 CLI 调用，采用前留意客户端的执行方式。

## 使用证据

- [AdonisJS Starter Kit #38](https://github.com/enzopita/adonisjs-starter-kit/pull/38) 记录了七个表单改用 FieldGroup，以及选择器和菜单的分组调整。
- [用户反馈 #12036](https://github.com/shadcn-ui/ui/issues/12036) 指出上游指令指定了 `shadcn@latest`，这可能与项目锁定的 CLI 版本冲突。锁定 Skill 的提交不会同时锁定它调用的 CLI。

## 示例请求

> 对照项目现有的成员邀请表单，统一角色编辑弹窗中的字段分组、校验提示和菜单结构。复用已安装组件，不改权限逻辑，也不要覆盖已有主题。

## 安装上游版

```bash
npx skills@1.12.1 add shadcn-ui/ui --skill shadcn --global --agent pi codex
```

这里只安装指导文件。项目组件、CLI 和 [shadcn MCP](https://ui.shadcn.com/docs/mcp) 分别管理。
