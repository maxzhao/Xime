# 五笔拼音续输保护 TODO

## 当前状态

- 状态：review；阶段：交付，等待实际输入验证。
- 下一步：在实际应用确认下列输入路径；通过后合并 delta 并完成规格收敛。本次缺少设备，未将原规格中的旧规则改写为已验证行为。

## 清单

- [x] 发布 proposal/delta，更新规格索引和维护日志。
- [x] 实现当前有效拼音 Prism 的完整／模糊音节及末尾前缀判断，保护四码和五码规则。
- [x] 运行相关构建和既有检查，记录实际覆盖与缺口。
- [ ] 实际应用确认 `fushijiao`、`jiang`／`guang` 不被截断，冲突五笔可明确选词，以及非冲突 `fcol`／`wgku` → `a` 自动上屏。
- [x] 记录不合并原因，保留任务 review、proposal/delta draft。
- [ ] 实际输入证据充分后合并已批准 delta，更新原规格直接关联条款、摘要及验收，并完成任务。

## Changed Files

- `app/src/main/jni/librime_jni/rime_jni.cc`：复用有效 `reverse_lookup` 字典 Prism；正常／模糊完整音节边界和末尾音节前缀保护四码／五码自动提交，不将声母简拼当作保护路径。资源不可用时不自动提交。
- `.maxa/specs/changes/protect-mixed-pinyin-continuation/proposal.md`、`.maxa/specs/changes/protect-mixed-pinyin-continuation/specs/wubi-pinyin-input/spec.md`：用户批准的行为 delta，保持 draft。
- `.maxa/specs/index.md`、`.maxa/specs/log.md`：关联待验收变更及未合并原因。
- 本任务 `_meta.yaml`、`plan.md`、`todo.md`：关联规格、实施状态和验收缺口。

## Validation

| 检查 | 实际结果与覆盖 |
| --- | --- |
| `git diff --check` | 通过；仅差异格式检查。 |
| `./gradlew :app:assembleDebug -Pxime.abi=arm64-v8a --console=plain` | 首次失败：`SDK location not found`。复用现有 SDK，通过命令前缀 `export ANDROID_HOME="$HOME/Android/Sdk" ANDROID_SDK_ROOT="$HOME/Android/Sdk"` 重试后 `BUILD SUCCESSFUL in 14s`，包含 JNI/CMake 构建。 |
| 同一 SDK 前缀下，`./gradlew :app:testDebugUnitTest -Pxime.abi=arm64-v8a --tests 'com.kingzcheung.xime.rime.WubiPinyinSchemaTest' --console=plain` | `BUILD SUCCESSFUL in 2s`；只覆盖既有混输配置、模糊音规则及字典读取兼容，不证明原生输入／UI 已验证。 |
| `$HOME/Android/Sdk/platform-tools/adb devices -l` | 只有 `List of devices attached`，无连接设备；实际应用路径未运行。 |

## Blockers And Decisions

- 没有连接设备；无法证明实际 `fushijiao` 输入、明确选词及非冲突五笔顶字效果。允许用户检查 scoped 修改，但不宣称验证完成或接受／合并规格。
- 只修改混输边界；不改词库、排序、纯五笔、模糊音配置或组句，不新增或修改测试代码，不安装 APK。
- 自带词库未找到“俯视角”；保证组合态不截断不等于保证该整词候选存在。
- 根因及代码所有者已确定；恢复时不要重新探索整个项目。按 plan 的精确路径恢复 proposal/delta 与原规格。
