---
title: 本地构建与 GitHub 发布如何区分？
type: topic
updated: 2026-10-10
status: active
sources: ["[[rules/manual-github-release]]", "[[specs/arm64-release-build/spec]]"]
---

> **TLDR**: ARM64 recipe 验证本地 APK；fork 手动发布另有完整五资产、测试签名披露、tag 确认和 draft 校验契约。

## 按问题读取

- **只需本地 ARM64 安装包？** [[specs/arm64-release-build/spec]] 定义 `just build-release-arm64`、`xime.abi`、`xime.localInstall`、签名验证及摘要输出。该 owner 仍为 draft，不能由 topic 推断已全面验收。
- **准备手动 GitHub Release？** [[rules/manual-github-release]] 是完整流程来源：四种 ABI 加 universal，不能把单 ABI recipe 当作最终发布构建；先确认 tag，再按 draft→上传→精确资产校验→公开顺序执行。
- **为什么同用 debug key 却是不同流程？** 本地 recipe 选择测试签名；fork 发布策略是用户另行指定的来源规则，需披露不能覆盖其他密钥签名版本，不代表生产签名通用策略。
- **推 tag 前有什么阻塞？** [[rules/manual-github-release#规则来源与当前限制]] 记录 `.github/workflows/release.yml` 仍可由 `v*.*.*` 触发。先处理自动路径；本图不授权禁用 workflow、发布或删除 tag。
