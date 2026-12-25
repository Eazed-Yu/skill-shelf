# Swarm Page Builder

[上游仓库](https://github.com/cxyax/swarm-cursors-skills) · [核对版本 f8ab2212](https://github.com/cxyax/swarm-cursors-skills/blob/f8ab221244c15273277289b8ae546e0a70313f79/skills/swarm-page-builder/SKILL.md) · 2026-12-26

专项收藏，适合在 React 产品演示页中展示多个光标协作构建页面的过程。

## 适用边界

上游提供可编辑的场景和模板。它依赖文档滚动，每页只支持一个实例。已有独立滚动容器的工作台需要先评估布局是否兼容。日常处理订单、审批或数据录入时，优先考虑直接呈现业务内容。

## 使用证据

仅核对上游资料。暂缺可据以判断实际业务收益的独立使用反馈。[来源说明](https://github.com/cxyax/swarm-cursors-skills/blob/f8ab221244c15273277289b8ae546e0a70313f79/skills/swarm-page-builder/references/provenance.md) 提醒部分参考项目的授权范围未明确，公开分发前应单独核对素材和代码权利。

## 示例请求

> 阅读现有 React 路由和布局，判断独立产品演示页是否满足文档滚动和单实例要求。列出接入点、样式隔离范围与卸载清理要求，先不改代码。

## 安装上游版

```bash
npx skills@1.12.1 add cxyax/swarm-cursors-skills --skill swarm-page-builder --global --agent pi codex
```

安装后，模板留在技能目录中。将它接入 React 项目之前，先核对素材授权和现有布局。
