---
title: 五笔拼音混输续输保护
created: 2026-10-02
updated: 2026-10-02
doc_role: change-proposal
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

# Proposal: protect-mixed-pinyin-continuation

## Intent And Scope

用户输入 `fushijiao` 时，四码 `fush` 的五笔首选在输入 `i` 前被提交。现有规格以首选来源决定五码顶字，无法表达仍可延续的拼音意图。

- 修改 `wubi86_pinyin` 四码／五码自动提交的冲突优先级；全拼／模糊拼音及末尾音节前缀优先。
- Delta: `.maxa/specs/changes/protect-mixed-pinyin-continuation/specs/wubi-pinyin-input/spec.md`。
- Stable owner: `.maxa/specs/wubi-pinyin-input/spec.md`。
- 非目标：纯五笔、候选排序、词库扩充、拼音组句、模糊音配置、五笔码标注及新设置。

## Compatibility And Acceptance

- 用户已选择拼音续输优先：冲突五笔编码须用空格或选词确认；非冲突编码保留自动上屏。
- 简拼输入能力不变，但任意声母简拼不作为阻止五笔自动上屏的依据。
- 验收以 delta 的两条修改规则及 Validation 为准。自带词库未包含“俯视角”，本变更不承诺整词候选。
- 实际应用输入路径未验证前保持 draft，不合并原规格；详细检查与缺口由 TaskAdmin `master/5` 记录。

## Source Trace

- 用户报告 `fush` → `i` 提前提交“卖辣椒”，并批准推荐的拼音保护方案。
- `app/src/main/jni/librime_jni/rime_jni.cc`: `maybeCommitWubiBeforeFifthKey`、`maybeCommitUniqueFourCodeWubi`。
- TaskAdmin task: `master/5`。
