# Interface Design

[上游仓库](https://github.com/Dammyjay93/interface-design) · [核对版本 2f9be320](https://github.com/Dammyjay93/interface-design/blob/2f9be3206855bcb2d1d0af262c8bae25cba6658d/.claude/skills/interface-design/SKILL.md) · 2026-12-26

适合从零规划管理后台，或为已有产品补齐跨页面的设计规范。尤其适合回答「同一组数据，不同角色进入页面后应该先看到什么」。

## 适用边界

可以把表格密度、主操作位置、状态用色等已确认的决定写入项目的 `.interface-design/system.md`，方便后续会话沿用。已有团队设计规范时先对齐它，避免维护两份互相冲突的规则。上游包含浏览器验收步骤，只做静态评审时应注明证据范围。

## 使用证据

- [iPMS #61](https://github.com/kedarbh/iPMS/pull/61) 记录了不同角色的首页设计。只读用户看到项目概况，工程师看到待结算款项，项目经理看到待审批队列。各页面共用焦点样式和间距规范。
- [Dashi #10](https://github.com/oneLouder-repo/dashi/pull/10) 将后台样式和设计决策单独保存，并用 [Web Design Guidelines](web-design-guidelines.md) 复查键盘操作。团队保留了自己的文案大小写习惯。

这些记录展示了实施方法，未提供用户完成任务耗时的前后对比。

## 示例请求

> 为只读人员和审批人员规划两种订单工作台。先列出各自的高频任务，再给出默认列、筛选条件和主操作。沿用现有组件，说明哪些决策值得跨页面复用。

## 安装上游版

```bash
npx skills@1.12.1 add Dammyjay93/interface-design --skill interface-design --global --agent pi codex
```

这里只选取界面设计 Skill。上游 Claude Code 插件附带的斜杠命令不包含在内。
