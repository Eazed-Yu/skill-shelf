# pi-subagents

在 Pi 中将调研、评审、实现和工作流委派给独立子代理，支持并行和后台执行。

> 并行启动三个 `reviewer` 子代理检查这次改动：分别看逻辑正确性、测试覆盖和不必要的复杂度。

```bash
pi install npm:pi-subagents
```

需要 Pi ≥ 1.2.0。内置 `researcher` 和 `evidence-auditor` 需子会话可用 `pi-web-access`；如不需要内置的 `/council` 提示词或技能，可在 `~/.pi/agent/settings.json` 的包配置中通过 `-prompts/...` / `-skills/...` 过滤。

仅核对上游资料。

[上游仓库](https://github.com/nicobailon/pi-subagents) · [核对版本 v0.91.0](https://github.com/nicobailon/pi-subagents/tree/v0.91.0) · 2026-12-30
