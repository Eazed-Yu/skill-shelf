# Diagnosing Bugs

为疑难 Bug 和性能退化建立「复现闭环 → 最小化 → 多假设排序 → 埋点验证 → 回归测试 → 清理」的排查流程。

> 排查这个接口偶发 500 的问题。先构造可稳定复现的最小脚本并跑红，再给出 3 个可证伪的假设排序，不要直接猜原因改代码。

```bash
npx skills@1.12.1 add mattpocock/skills --skill diagnosing-bugs --global --agent pi codex
```

强依赖可自动运行的复现闭环；若无法构造自动复现，会要求提供脱敏日志或改用内置 `scripts/hitl-loop.template.sh` 引导人工复现。输出命令和抓包内容前需先脱敏密钥。

仅核对上游资料。

[上游仓库](https://github.com/mattpocock/skills) · [核对版本 558baad3](https://github.com/mattpocock/skills/blob/558baad362af1352fb24c7998d758ba15ed8d581/skills/engineering/diagnosing-bugs/SKILL.md) · 2026-12-30
