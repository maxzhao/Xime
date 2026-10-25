# 五笔拼音续输保护 TODO

## 当前状态

- 状态：done；阶段：用户人工验收后的正式提升完成。
- 下一步：none；`master/6` 已完成输入删除、正式 owner/引用/metadata/whitespace 检查。详细本次提升证据保留在该操作 TODO。
- 2026-10-10 用户明确确认 `.maxa/specs/changes/` 已通过人工验收；本任务的续输保护已合并 `.maxa/specs/wubi-pinyin-input/spec.md`。2026-10-02 无设备的自动/人工证据保持原值，不改写历史。

## 清单

- [x] 发布 proposal/delta，更新规格索引和维护日志。
- [x] 实现当前有效拼音 Prism 的完整／模糊音节及末尾前缀判断，保护四码和五码规则。
- [x] 运行相关构建和既有检查，记录实际覆盖与缺口。
- [x] 实际输入验收由用户于 2026-10-10 明确确认，范围为已选变更的输入保护、明确选择及非冲突五笔边界；本次 Agent 未重新运行设备交互。
- [x] 记录 2026-10-02 当时不合并原因，曾保留任务 review、proposal/delta draft。
- [x] 用户验收后合并两条同名四码／五码规则及保护定义，更新正式 owner 的摘要、场景、边界与验收；删除输入与检查由 `master/6` 记录。

## Changed Files

Historical retired inputs: 下列 `.maxa/specs/changes/protect-mixed-pinyin-continuation/` 路径于 2026-10-10 完成提升后删除，保留为历史变更记录，不再是当前依赖。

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
| `$HOME/Android/Sdk/platform-tools/adb devices -l` | 2026-10-02 只有 `List of devices attached`，无连接设备；当时实际应用路径未运行。 |
| 用户人工验收，2026-10-10 | 当前用户明确声明选中 changes 已通过人工验收；覆盖 delta 的续输保护与非冲突边界，作为本次提升依据。本次 Agent 未重跑设备路径；历史 not-run 不改写。 |

## Blockers And Decisions

- 历史限制（2026-10-02）：当时没有连接设备，Agent 未运行实际输入检查。当前验收（2026-10-10）：用户声明选中 changes 人工验收通过；以该声明完成提升，不将原 adb 空设备结果重标为通过。
- 只修改混输边界；不改词库、排序、纯五笔、模糊音配置或组句，不新增或修改测试代码，不安装 APK。
- 自带词库未找到“俯视角”；保证组合态不截断不等于保证该整词候选存在。
- 根因及代码所有者已确定；恢复时直接读 `.maxa/specs/wubi-pinyin-input/spec.md` 两条同名规则与本 TODO，不重建已删除 proposal/delta。
