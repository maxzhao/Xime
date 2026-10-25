---
title: 实体键盘英文透传与完整按键生命周期
created: 2026-10-22
updated: 2026-10-22
doc_role: change-proposal
authority: proposed
status: draft
validation:
  automated: passed
  human: not-run
change_id: preserve-hardware-key-events
capability: physical-keyboard-input
sources:
  - app/src/main/java/com/kingzcheung/xime/service/XimeInputMethodService.kt
  - app/src/main/java/com/kingzcheung/xime/service/ImeKeyRouter.kt
confidence: high
---

# Proposal: preserve-hardware-key-events

## Intent And Scope

实体按键目前混入软键盘文本提交路径；特殊键回退在每次按下后立即合成松开，破坏游戏中的持续按住语义。用户已确认：英文实体键盘按普通硬件键盘工作，中文遵循输入法规则，先同步规格后实施。

- In scope: 英文实体按键透传、中文输入法处理及未消费事件回退、按键配对和会话终止清理。
- Non-goals: 屏幕软键盘、游戏专用模式、调整系统连发频率、插件或输入方案重构。
- Capability delta: [physical-keyboard-input](specs/physical-keyboard-input/spec.md)；现有 owner: [physical-keyboard-input](../../physical-keyboard-input/spec.md)。

## Compatibility And Risks

- 实体英文输入不再参与 Xime 的英文联想／替换；屏幕键盘不变。
- 英文状态仅保留单击右 Shift 的中英文切换；中文选词、模式选项快捷键及长按空格／Ctrl+0 语音拦截不抢占英文按键。
- 同一次按压期间切换模式不得漏松开；目标切换不得向新目标补送旧按键。

## Acceptance

以 delta 的命名规则和 Validation 为准。代码／构建检查不能代替实际游戏长按、松手和中文输入验证；无已连接设备时保持 draft，不合并现有 owner。
