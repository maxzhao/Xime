---
title: 实体键盘英文透传与按键配对变更规格
created: 2026-10-22
updated: 2026-10-22
type: source
doc_role: spec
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
  - app/src/main/java/com/kingzcheung/xime/rime/RimeEngine.kt
confidence: high
---

# Delta Spec: physical-keyboard-input

## ADDED Requirements

- **English Physical Keyboard Passthrough**: 英文状态以有序读取的 Rime `ascii_mode` 为准。除单击右 Shift 的中英文切换外，实体字母、数字、标点、空格、编辑／方向／功能键和修饰组合必须把原始 `KeyEvent` 交给当前宿主；不得改成 `commitText`、合成点击、英文联想替换、中文候选快捷键或语音快捷键。必须保留 `action`、`downTime`、`eventTime`、`repeatCount`、`keyCode`、`scanCode`、`metaState`、`deviceId`、`source` 和 flags；系统负责连发，不新增定时器。屏幕软键盘行为不变。
- **Physical Key Press Ownership And Pairing**: 支持的实体按键按设备和按键分别跟踪，一次按压的首次按下、重复按下及真实松开必须保序。首次按下决定宿主／输入法归属，期间切换中英文不得改变其归属；宿主收到首次按下后必须收到后续重复和一次真实松开，不得在重复期间合成松开。被输入法消费的按压不得把孤立重复或松开泄漏给宿主。会话终止或新输入目标到来时，必须取消待发旧事件／语音工作，在仍有效的原连接上释放已转发但未松开的键并清除跟踪，不得把旧按键发送给新目标。

## MODIFIED Requirements

- **Rime-First Routing With Safe Host Fallback**: 中文状态下，支持的实体可打印、修饰、编辑及特殊键必须经同一有序派发交给 Rime，使用 Android 键盘布局解析和显式 Rime modifier 映射；保留显示候选映射与既有中文快捷键。Handled 必须应用权威提交／组合／候选结果并消费按压；仅首次按下的权威 Unhandled 且无输入法待处理状态时，才允许将原始按键流交给宿主，不再调用软键盘文本输入兜底或补发松开。Unavailable 必须消费，不得伪造文本或宿主修改。已归属宿主的按压后续事件不再让 Rime 抢占；已归属输入法的重复／松开仍由输入法处理。转发重入必须绕开 Xime 路由，避免递归或重复提交。英文状态由 `English Physical Keyboard Passthrough` 决定。
- **Exact Hardware Option Shortcuts**: 仅中文状态识别精确 `Ctrl+.` 和 `Shift+Space`，分别通过 Rime 切换 `ascii_punct` 和 `full_shape`；前者不得额外带 Shift/Alt/Meta，后者不得额外带 Ctrl/Alt/Meta。Rime 选项实际变化时持久化并显示对应标点／宽度状态；未变化或选项不可用时不得宣称变化。英文状态原始转发这些组合，不作为输入法选项快捷键。
- **Right Shift Reports Actual Mode Changes**: 中英文状态均保留右 Shift 的输入模式切换，按下／松开必须按序送 Rime，比较按下前与松开后的 `ascii_mode`；仅松开时模式实际改变才显示中英文状态，左 Shift、缺失结果或未变化必须静默。英文右 Shift 作为组合修饰键时必须保留正常宿主组合键语义，不能因为英文字符未送 Rime 而误判为单击切换。右 Shift 的系统连发不得重新执行首次按下动作。
- **Voice Shortcuts Are Gated By STT Availability**: 仅中文状态且 STT 启用时，精确 `Ctrl+0`／`Ctrl+Numpad0` 在首次按下切换常驻语音一次并消费其重复和匹配松开；无 Shift/Ctrl/Alt/Meta 的空格等待松开，短按派发一次普通空格，长按达到 Android 阈值启动非常驻语音，松开结束语音且不插入空格。STT 禁用时不捕获这些键；英文状态遵循原始透传。待发长按回调必须属于原会话，清理后不得在新目标启动语音；只消费实际被语音路径捕获的按压，不得吞掉其他 `0` 键松开。

## Validation

- 英文透传／配对：实际游戏或已有宿主长按方向键、W/A/S/D、空格，组合按键并逐个松开 → 持续按住有效、连发保留、松手立即停止；编辑器长按字母／退格和 Shift/Ctrl 组合正常；英文没有语音抢占或英文候选替换。
- 模式／会话：右 Shift 单击切换；右 Shift+字母正常输入大写且不误切换；按住普通键时切换模式或切换输入目标 → 不粘键、不泄漏旧事件。
- 中文行为：组词、显示候选数字／分号／引号选词、方括号翻页、组合态编辑、模式选项和启用 STT 后的空格／Ctrl+0 语音保留；未处理键向宿主完整回退。
- 补充检查：现有 `KeyCodeMapperTest`、`HardwareOptionShortcutTest`、`RightShiftModeChangeTrackerTest`、`CandidateShortcutResolverTest` 及 `:app:compileDebugKotlin`；仅证明各自映射／解析和编译，不证明真实宿主事件流。

## Current Coverage Gap

ARM64 Debug 构建及上述四组现有定向检查通过；这些检查不覆盖完整宿主事件流。`adb devices -l` 无连接设备，以上实际交互尚未验证；`human: not-run`，不得据编译／单元检查结果合并为已验收规格。

## Source Trace

- Existing owner: [physical-keyboard-input](../../../../physical-keyboard-input/spec.md)；MODIFIED 名称与其同名 Requirement 对应。
- `app/src/main/java/com/kingzcheung/xime/service/XimeInputMethodService.kt`: `onKeyDown`、`onKeyUp`、转发及输入会话边界。
- `app/src/main/java/com/kingzcheung/xime/service/ImeKeyRouter.kt`: 有序硬件路由、候选／模式处理。
- `app/src/main/java/com/kingzcheung/xime/rime/RimeEngine.kt`: 权威模式查询和 tri-state 派发。
