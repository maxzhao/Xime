---
title: 五笔拼音续输保护行为差异
created: 2026-10-02
updated: 2026-10-02
type: source
doc_role: spec
authority: proposed
status: draft
merged_to: []
validation:
  automated: not-run
  human: not-run
archive_state: retained
change_id: protect-mixed-pinyin-continuation
capability: wubi-pinyin-input
taskadmin_tag: master
taskadmin_id: 5
sources:
  - .maxa/specs/wubi-pinyin-input/spec.md
  - app/src/main/jni/librime_jni/rime_jni.cc
confidence: high
---

# Delta Spec: wubi-pinyin-input

## Scope And Terms

仅修改 `wubi86_pinyin` 的四码／五码自动提交；原规格的 Exact Wubi candidate 定义继续适用。

**受保护拼音路径**：按当前混输有效拼音 Prism，可以由正常／模糊完整音节覆盖全部输入，或者由这些音节加一个未完成的末尾音节前缀覆盖全部输入。不得依赖词条是否已有候选；不得把声母简拼作为该保护路径的音节。简拼输入能力和候选排序不变。保护判断资源不可用时不得自动提交，明确选词仍可执行。

## MODIFIED Requirements

### Requirement: Exact Four-Key Wubi Auto-Commit

第四个原始字母处理完成后，系统必须先检查当前四字母是否存在受保护拼音路径；存在时不得按五笔规则自动上屏。不存在且当前四字母段恰有一个 exact Wubi candidate 时，必须将其提交一次并清空组合态。零个或多个 exact Wubi candidate 必须保留组合态；拼音来源与五笔补全候选不得计入五笔唯一性。

### Requirement: Fifth Key Commits The Current Exact Wubi First Candidate

在四字母组合态末尾追加第五个字母前，系统必须检查追加后五字母是否存在受保护拼音路径；存在时必须保留五字母在同一组合态，即使当前首选是 exact Wubi candidate。不存在且当前首选是 exact Wubi candidate 时，必须提交首选一次，并将第五个字母保留为新组合态的首字母。当前首选是拼音来源或其他非 exact Wubi candidate 时，必须继续原组合态。纯五笔方案行为不变。

序列边界：输入 `fush` → `i` → `jiao` 时，`fu` 加 `sh` 前缀／`shi` 完整音节构成保护路径，不得在第四／第五个字母触发五笔自动提交；本规则不保证词库之外的“俯视角”整词候选。

## Validation

- 两条修改规则 — 在实际应用输入 `fushijiao`、`jiang`、`guang` → 拼音输入不被四码／五码规则截断；冲突五笔可用空格或选词提交。
- 非冲突边界 — 在实际应用输入 `fcol` 与 `wgku` 后追加 `a` → 前者唯一四码上屏，后者五码顶字并保留 `a`；任意声母简拼不得大面积阻止五笔顶字。
- 原生构建与既有 `WubiPinyinSchemaTest` 为补充检查，不替代实际输入验证；详细结果由 TaskAdmin `master/5` 的 TODO 记录。无设备时保持 draft，不合并原规格。

## Source Trace

- Stable owner: `.maxa/specs/wubi-pinyin-input/spec.md`，以上两个同名 Requirement。
- Proposal: `.maxa/specs/changes/protect-mixed-pinyin-continuation/proposal.md`。
- TaskAdmin task: `master/5`；其 plan 拥有以上路径的 canonical association。
