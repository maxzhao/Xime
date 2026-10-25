# 迁移 Wiki 并提升已验收规格 TODO

## Current State

- Status: done；phase: completed；next: none。文件迁移、两项提升、输入清理和所需本地检查完成；原 task5 同步完成，task1 保持 review。

## Checklist

- [x] 迁移唯一 wiki 正文与维护事实，建立 rules/weave 路由并修复入口。
- [x] 合并两项已人工验收变更，处理旧规则被新拼音保护替代的语义。
- [x] 使七个现有规格独立可读，修正直接冲突，保留非选中草案及真实覆盖缺口。
- [x] 修复当前和直接关联 TaskAdmin 引用，记录规则映射与实际验收。
- [x] 删除已提升 changes 与旧 wiki，检查内容、元数据、链接、预算和 diff。
- [x] 记录最终 evidence/changed files，完成操作任务。

## Rule-To-Owner Mapping

Owner: `.maxa/specs/wubi-pinyin-input/spec.md`，当前 `authority: normative`、`status: active`。

| 历史输入规则组 | 正式规则 | 结果 |
| --- | --- | --- |
| complete: Configurable First-Use Mode | Configurable First-Use Default And Remembered Mode | 首次 English/config override、存在 saved value 后恢复优先、缺失不等于 false 保留 |
| complete: Accepted Physical Shortcuts | Physical Right Shift Switches Chinese/English；Physical `Ctrl+.` Toggles Punctuation Mode；Physical Candidate Selection And Paging | right/left 区分、raw commit once、标点持久化与 ;/'/[/] 条件保留；通用映射/状态由 physical-keyboard owner 负责 |
| complete: Source-Aware Wubi Four-/Five-Key Behavior | Exact Four-Key Wubi Auto-Commit；Fifth Key Commits The Current Exact Wubi First Candidate | 原来源规则被较新 protect 规则完整替换；非冲突 exact-Wubi 语义保留 |
| complete: Shared Fuzzy Pinyin | Fuzzy Pinyin Rules | 双方案、十组双向 fuzzy、长韵母优先保留 |
| complete: Pinyin-Origin Mixed Candidate Wubi Annotation | Annotate Only Pinyin-Origin Mixed Candidates | longest lowercase code + dictionary tie、两 surface、隐藏普通 comment 不隐藏代码、commit/index 不变保留 |
| complete: Engine-Authoritative Composition Keys | Composition State Is Engine-Authoritative；Composition Editing Key Semantics；No Duplicate Commit Or Fallback | ordered tri-state、busy 不授权 host、立即编辑矩阵与一次提交保留 |
| protect: 两条同名 MODIFIED Requirements | Exact Four-Key Wubi Auto-Commit；Fifth Key Commits The Current Exact Wubi First Candidate；Protected Pinyin path 定义 | normal/fuzzy 完整音节 + 最后前缀优先，不依赖已有词候选，不以声母简拼保护；资源缺失抑制自动提交；fushijiao/jiang/guang、fcol/wgku→a 与明确选词边界保留 |

没有 no-merge 项；没有新规则身份/anchor 改名；两个工作区全部成功提升后删除，包括 legacy design/tasks，不建 archive。完整 input 路径保留在 plan，删除后均为历史 retired inputs。

## Changed Files

- 新内容/视图：`.maxa/rules/manual-github-release.md`、`rules/index.md`、`rules/log.md`、`weave/index.md`、`weave/log.md`、`weave/topics/index.md`、`weave/topics/release-build-and-publication.md`（均相对 `.maxa/`）。
- 入口：`.maxa/AGENTS.md`、`.maxa/index.md`、`.maxa/inbox/index.md`、`.maxa/reports/index.md`。
- 七个 formal owner：plan 的完整 inventory；`.maxa/specs/index.md`、`.maxa/specs/log.md`。
- 直接引用修复：原 `master/1`、`master/3`、`master/5` 的 plan/TODO；只标记旧路径历史、替换当前依赖。原 task1 的独立复验保持 review；原 task3 的 done 与旧证据不变。
- 本 task plan/TODO/metadata，原 task5 状态更新为 done。
- 已删除的历史输入：`.maxa/wiki/`、`.maxa/specs/changes/complete-wubi-pinyin-input/`、`.maxa/specs/changes/protect-mixed-pinyin-continuation/` 及空 `.maxa/specs/changes/`；无 legacy archive 或兼容路由。

## Validation

| Check | Result And Scope |
| --- | --- |
| 用户人工验收，2026-10-10 | passed：用户明确声明两个选中 changes 已验收。Agent 本次未重新执行 Android 输入；不推断其他四个草案或 task1 独立 Space 复验已通过。 |
| 原 automated 证据复用 | `master/3` 的 JVM/debug/ARM64 build passed；`master/5` 的 ARM64 JNI build + `WubiPinyinSchemaTest` passed。历史 device not-run 不改写。 |
| owning source comparison | 当前 `rime_jni.cc` 的 hasProtectedPinyinPath/four/fifth helpers 与合并条款一致；`ImeKeyRouter` Unavailable 不回送；`ExtensionDictionaryManager.setEnabled` 部署后 save、rollback 日志/未检查返回值边界；justfile/Gradle release 条件核实。 |
| `git --no-pager diff --check` | passed（cleanup 前）；仅知识与规格/任务变更，无应用/测试/build/workflow 修改。 |
| `python3` 本地正文/metadata/link 验证 | passed：原发布流程在移除唯一新增 authority/workflow 限制段后与起始 Git 原件逐字符一致；14 个文件 frontmatter/independent-owner/唯一 Requirement 名称检查通过；33 个当前链接与锚点解析成功；Vault metadata 与身份字节不变；四个非选中 owner 保持 draft。初次链接解析只按根查找误报现有 report 的目录相对 link，修正为 root/local 两种已存在解析后通过。 |
| `@project-admin:/scripts/vault_doc_sizes.py --vault <project_dir>/.maxa/weave --json` | 返回 `[]`；最终全文件 UTF-8 字节核对：weave/index=327、log=577、topics/index=229、topic=1321，均在 2048/6144 对应预算内。不是 live graph 证据。 |
| 最终 `python3` 规则/删除/源码/元数据检查 | passed：63 个 Requirement identities 保留，未授权修改的规范条款逐字相同；7 个 owner 的 authority 与 sources 路径有效；旧 wiki/changes 不存在；发布正文及 Vault identity 保真；Git tracked diff 全部在 `.maxa/`，没有应用或测试改动。 |
| 最终 `python3` prose link/anchor/recovery 检查 | passed：33 个当前链接/anchor 可达，四个相关任务的退休输入均标记 historical，入口链完整。初次把源正文 Bash `[[ ... ]]` 当 wikilink 误报，按 Markdown code-fence 排除后复验通过；不修改保留的源正文。 |
| 最终 `git --no-pager diff --check` | passed；删除与引用修复后无 whitespace 错误。 |

## Decisions And Limits

- 发布 source 原文不压缩；新段只说明它不是自动 runtime 规则，以及 `.github/workflows/release.yml` 仍可由 `v*.*.*` 触发。迁移不代表发布策略已实际禁用自动 workflow。
- 正式输出删除任务字段、change 输入目录/回链、dated run history；保留行为强度、源码/测试依赖、实际覆盖缺口与原 requirement anchor。没有授权全面 token 优化或代码修复。
- 当前 Obsidian status：primary、external_ops_allowed=true，但 config_registered=false、graph_ops_ready=false，`Project Vault could not be resolved: Vault not found.`。本操作使用允许的本地迁移/link checks，不声称 live backlinks/search 通过，不注册/重定向 Vault，不强制同步。
- 恢复：plan 中 Git 起点及 source→owner→view mapping；不建立永久旧区 archive，不重建已提升 inputs。后续用户改动保持用户所有。
