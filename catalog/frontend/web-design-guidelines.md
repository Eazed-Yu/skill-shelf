# Web Design Guidelines

[上游仓库](https://github.com/vercel-labs/agent-skills) · [核对版本 18e8440f](https://github.com/vercel-labs/agent-skills/blob/18e8440f8e9eebe072fe1617bf19af957e942a97/skills/web-design-guidelines/SKILL.md) · 2026-12-26

适合在提交前按文件审查交互细节，尤其是表格语义、表单反馈、键盘焦点和筛选状态。

## 适用边界

要求每个问题带文件位置、影响及修复建议。源码可以证明按钮缺少可访问名称，实际设备上的手势表现则需要额外证据。只读源码时，把无法确认的现象单独标出。

## 使用证据

- [API Foundry #499](https://github.com/SebastienDegodez/api-foundry/pull/499) 为多张表的列头添加了 `scope="col"`，并调整了当前工作流的行标记。界面外观几乎不变，辅助技术获得了更明确的语义。
- [用户反馈 #300](https://github.com/vercel-labs/agent-skills/issues/300) 指出旧版在客户端无法联网读取规则时存在缺口。上面链接的 1.1.0 版本已附带规则快照，安装时要保留 `references/command.md`。

## 示例请求

> 只读审查这次订单页的改动。重点看表头语义、筛选后返回列表时的状态和表单提交失败后的恢复路径。每条发现给出文件位置与用户影响，避免泛泛的审美建议。

## 安装上游版

```bash
npx skills@1.12.1 add vercel-labs/agent-skills --skill web-design-guidelines --global --agent pi codex
```

这个仓库还提供其他技能。单独复制时，需要同时保留 references/command.md 中的审查规则。
