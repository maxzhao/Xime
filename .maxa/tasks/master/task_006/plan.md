# 迁移 Wiki 并提升已验收规格

## Goal And Scope

- Work type: implementation。迁移 `.maxa/wiki/` 到内容所有者与精简 weave；提升用户已确认人工验收的两个五笔拼音 changes；使现有七个规格符合独立正式输出边界。
- 只改知识、规格、入口和直接关联 TaskAdmin 记录；不改应用、测试、构建、workflow、签名或外部服务。其他四个未获本次人工验收的草案保留 draft。
- 人工输入：当前用户明确声明 `.maxa/specs/changes/` 已通过人工验收。历史 automated/human not-run 不改写为当时 passed。

## Inputs And Recovery

- 项目规则：`.maxa/AGENTS.md`、`.maxa/index.md`；SpecAdmin authoring/change-workflow、ProjectAdmin wiki-to-weave/weave、TaskAdmin execution-protocol。
- Git 原件：开始时工作区干净，HEAD `9d025879e0eae19803ee83550d602e3685c6dc2f`；所有 wiki/specs 输入已跟踪。可用 `git show <commit>:<path>` 恢复原文；禁止覆盖用户后续改动。
- 实现证据：原任务 `master/3` 与 `master/5` 的 plan/TODO、`rime_jni.cc` 当前保护逻辑、既有构建和 schema 检查。`master/1` 仍有单独 Space 复验门禁，不因本次验收自动完成。
- Vault 为 primary，schema_version=1；Obsidian 未注册，`graph_ops_ready=false`、`Project Vault could not be resolved: Vault not found.`。使用允许的本地文件迁移和链接检查；不 setup、不借用其他 Vault、不强制扫描。

## Migration Mapping

| Source | Content owner | Derived view | Disposition |
| --- | --- | --- | --- |
| `.maxa/wiki/manual-github-release.md` | `.maxa/rules/manual-github-release.md` | `.maxa/weave/topics/release-build-and-publication.md` | 原文无损移动；标明规则来源和仍可触发的自动 workflow 冲突 |
| `.maxa/wiki/index.md` | `.maxa/rules/index.md`、`.maxa/weave/index.md` | topic index | 入口替换，不复制旧 router |
| `.maxa/wiki/log.md` | `.maxa/rules/log.md` | 无 | 保留原维护事实，删除旧目录 |

## Spec References

- Proposal/change: `.maxa/specs/changes/complete-wubi-pinyin-input/proposal.md`、`.maxa/specs/changes/protect-mixed-pinyin-continuation/proposal.md`。
- Delta specs: `.maxa/specs/changes/complete-wubi-pinyin-input/specs/wubi-pinyin-input/spec.md`、`.maxa/specs/changes/protect-mixed-pinyin-continuation/specs/wubi-pinyin-input/spec.md`。
- Formal target inventory: `.maxa/specs/wubi-pinyin-input/spec.md`、`.maxa/specs/physical-keyboard-input/spec.md`、`.maxa/specs/ime-session-lifecycle/spec.md`、`.maxa/specs/extension-dictionaries/spec.md`、`.maxa/specs/extension-dictionary-management/spec.md`、`.maxa/specs/arm64-release-build/spec.md`、`.maxa/specs/voice-input-host-compatibility/spec.md`。
- Historical retired inputs: 上述 proposal/delta 所在两个工作区已于 2026-10-10 完成提升并删除，不再是活跃依赖。本任务仅保留规则映射与结果，不保留 proposal/delta 副本；当前行为从 formal target inventory 读取。

## Implementation

1. 发布本操作任务并置 in-progress；确认当前 tag=master。
2. 无覆盖移动发布流程到 rules，保留全文和原维护事实；创建单个跨源码发布 topic、各级 index/log，修复 AGENTS/root/inbox 和直接关联 report routing。
3. 将原 complete change 的六组规则核对正式所有者；较新 protect change 完整替换同名四码／五码规则，补足定义、摘要、边界、场景、验收。保留其他原行为及 anchor，wubi owner 置 normative/active。
4. 七个规格移除任务字段、任务/change 回链和执行历史；保留源码/测试依赖、验收与实际覆盖缺口。直接修正硬件 unavailable 兜底冲突、词典管理部署后持久化顺序及 rollback 实际边界、ARM64 本地构建与 fork 发布策略的所有权区分。
5. 修复当前索引与直接关联任务的活跃输入引用；原任务历史记录不改写旧验证。task5 追加本次人工验收与 formal owner 收敛记录；task1 仅修复引用，保留 review。
6. 在本 TODO/spec log 记录规则映射、替代关系和真实验收；删除两个成功提升工作区及空 changes/wiki 父目录，不建立 archive。
7. 验证文件保真、元数据、链接/anchor、入口、weave bytes、正式规格独立性、删除范围与 `git diff --check`，再完成任务。

## Acceptance And Validation

- 发布流程唯一正文完整保存；wiki 不再存在；rules/weave 可从根入口到达，metadata 与 Vault identity 不变。
- 六组原规则已有正式 owner；旧来源条件被拼音保护优先级正确替代，不承诺“俯视角”词库候选；原实机 not-run 历史保留在其原任务。
- 两个 change 工作区不存在，当前导航无已删除引用；正式 owner 无执行任务/change 依赖。
- 其他草案保持实际 authority/coverage；任何矛盾修正只在已观察源码边界进行，不扩展为代码修复。
- 最小检查：本地 source/body 对照、frontmatter 解析、现有引用/anchor 检查、weave `vault_doc_sizes.py`、`git diff --check`。复用既有应用构建/schema 和用户人工验收，不重跑 Android 全套、不新增 UI 测试。
- Live graph 检查不可用：记录 file-only 范围，不宣称 Obsidian backlinks/search 验证通过。

## Failure Handling

- 目标碰撞、行为含义冲突或必需检查失败：保留依赖输入，在 TODO 记录具体阻塞，停止相关删除；独立已验证部分可继续。
- 不将草案格式、任务 done 或历史 accepted 单独视为产品验收。当前用户验收仅适用于选中 changes。
