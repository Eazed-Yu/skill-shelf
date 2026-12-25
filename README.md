# Skill Shelf

一份中文 Agent Skills 收藏夹。从企业软件和开发者工具的前端做起，记录每个 Skill 适合处理哪类任务、实际项目用它改了什么、什么时候该换个办法。

## 按任务找 Skill

| 手头的任务 | 收藏笔记 | 选择依据 |
| --- | --- | --- |
| 从零规划后台，给不同角色安排工作台 | [Interface Design](catalog/frontend/interface-design.md) | 有项目把角色差异和通用界面规范分开维护 |
| 用 shadcn/ui 实现表单、菜单和弹窗 | [shadcn](catalog/frontend/shadcn.md) | 有项目按组件组合规则统一了七个表单 |
| 复查表格、键盘操作、表单反馈 | [Web Design Guidelines](catalog/frontend/web-design-guidelines.md) | 有具体修复记录，规则可以按文件和行号核对 |
| 制作多光标协作演示页 | [Swarm Page Builder](catalog/frontend/swarm-page-builder.md) | 专项收藏，目前仅核对了上游资料 |

## 组合使用

以订单后台为例，客服需要尽快找到一笔订单，财务需要核对一批退款。先用 **Interface Design** 确定两个角色各自最常用的筛选条件、默认列和操作入口。项目采用 **shadcn/ui** 时，再用 **shadcn** 复用现成的表单和菜单。最后用 **Web Design Guidelines** 看一遍改动，检查筛选状态能否恢复、错误提示能否指导用户继续操作。

如果只是修复一个图标按钮缺少可访问名称的问题，直接看第三份笔记就够了。

## 如何阅读

- 每篇笔记都链接到上游仓库和核对过的版本。想了解当前实现可看上游，复查当时的判断可看固定版本。
- 公开 PR 能说明项目采用了哪些做法。用户报告能说明具体环境下遇到的问题。两者都不能单独证明普遍的效率提升。
- 这里只保存笔记和公开链接。安装前请查看上游许可、脚本、工具权限和版本要求。收藏本仓库不会安装任何 Skill。

## 补充收藏

复制 [条目模板](TEMPLATE.md) 到 `catalog/<领域>/<skill-name>.md`，再在首页补一行。按主要用途归档一次，跨领域复用时直接链接同一篇笔记。缺少独立使用反馈时请标注证据范围。
