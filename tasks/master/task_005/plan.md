# 五笔拼音续输保护实施计划

## 目标与范围

- 类型：implementation。用户已同意：`wubi86_pinyin` 的全拼／模糊拼音路径优先于四码唯一上屏及五码顶字；非冲突五笔保留自动上屏，冲突编码用空格或选词确认。
- 修改所有者：`app/src/main/jni/librime_jni/rime_jni.cc`。保持纯五笔、候选排序、模糊音配置、五笔码标注和词库不变；不增加设置、组句能力或测试框架。
- 根因：现有提交规则只识别五笔候选来源及四字母段，不识别可延续的拼音。既有规格明确允许这种冲突，需要独立 delta。

## Spec References

Historical inputs: proposal/delta 已于 2026-10-10 在用户确认人工验收后，由提升操作 `master/6` 合并正式 owner 并删除。以下输入路径仅作为历史记录，不再是活跃依赖；恢复行为从正式 owner 与本任务 TODO 读取。原无设备时的 draft/review 决定保留为当时事实。

- Proposal/change: `.maxa/specs/changes/protect-mixed-pinyin-continuation/proposal.md`
- Delta specs: `.maxa/specs/changes/protect-mixed-pinyin-continuation/specs/wubi-pinyin-input/spec.md`
- Stable owners: `.maxa/specs/wubi-pinyin-input/spec.md`

## 实施步骤

1. 发布关联 proposal/delta，并更新 `.maxa/specs/index.md` 和 `log.md`。
2. 复用当前混输方案有效 `reverse_lookup` 字典的 Prism；仅沿正常／模糊完整音节推进，并允许最后一个音节为未完成前缀。简拼仍可输入，但任意声母简拼不作为自动提交保护依据；不依赖候选是否已出现。
3. 四码唯一上屏前检查当前四字母；五码顶字前检查四字母加新字母。存在上述拼音路径则保留输入；字典不可用时保守不自动提交。复用 Rime 资源解析，不硬编码私有路径或另建音节表。
4. 运行最小相关构建和既有检查，记录覆盖边界。实际设备重复 `fushijiao`、`jiang`／`guang`、唯一 `fcol` 和歧义 `wgku` 后输入 `a`；冲突拼音不自动提交，非冲突五笔规则保留。
5. 有实际输入验证时收敛 delta；缺少必要验证时保持 proposal/delta 为 draft、任务为 review，并交付 scoped 修改，不合并未验证行为到原规格。

## 验收与失败处理

- `fush`、`fushi` 可沿 `fu` 加 `sh`／`shi` 拼音路径延续，不再被五笔候选截断；同一保护涵盖第四码和第五码。
- 不把 `wgkua` 等必须依赖任意声母简拼的序列当作上述拼音保护路径；保留非冲突五笔规则和明确选词。
- 补充检查：`./gradlew :app:assembleDebug -Pxime.abi=arm64-v8a --console=plain`；既有 `WubiPinyinSchemaTest` 只验证配置／资源兼容，不代表原生输入行为已验证。遵守 UI Validation Boundary，不新增或修改测试代码。
- 当前 `adb` 不可用；不安装 APK、不搭建新自动化环境。必要检查失败记录实际错误；无实机证据时保留输入行为及词库覆盖的验收缺口。
- 自带词库未找到“俯视角”；本变更只保证输入不被截断，不承诺新增该整词候选。
