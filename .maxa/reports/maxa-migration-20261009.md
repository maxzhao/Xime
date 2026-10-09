# Xime Maxa Migration — 2026-10-09

## Purpose And Boundary

User requested moving this project to Maxa while retaining/restoring its local conversation history. This is a current-project framework migration, not an Android feature implementation or schema upgrade. ProjectAdmin owns migration evidence; existing TaskAdmin tasks retain their independent execution state.

- Existing schema-v1 Vault moved intact to `.maxa/`; the old physical root is retired, with no fallback alias or new initialization.
- Preserve `Xime`, business/build/dependency code, root `AGENTS.md`, Git history, task/spec IDs and historical acceptance facts. No Git commit or APK build/install.
- Preexisting JNI modification in `app/src/main/jni/librime_jni/rime_jni.cc`, modified spec routing/log and untracked draft/task files were included in the preservation boundary. JNI bytes remain identical to the pre-migration worktree, not reset to Git HEAD.

## Applied Changes

| Owner | Change / preserved contract |
| --- | --- |
| Agent entry | `.maxa/AGENTS.md`: Maxa branding, Ability Gate terminology and canonical root-path references; business scope, permissions and acceptance unchanged. |
| Metadata | Canonical five-field baseline: `name`, `schema_version`, `created`, `syncthing_folder_id`, `abilities`. Preserve `smx-knowledge::xime::712df88d`, `smx-knowledge-xime-712df88d`, `2026-09-12T21:02:53+08:00`, schema `1`; absent prior Ability choices become empty `{}`. Obsolete duplicate version, metadata-controlled root/private project path and descriptive legacy fields are removed from active metadata, with the original retained in backup. |
| Ignore configuration | Add canonical `abilities` and legacy `/mcp.json` guards to shared Syncthing rules; retain retired `skills` exclusions, not an active alias. Obsidian config preserves Vault name and prior `upload/` filter, adding standard runtime/local exclusions. Local `.stignore` remains exactly `#include .stignore-shared`. |
| References | 22 reviewed Markdown documents receive only `.supermax/` → `.maxa/` path normalization. No requirement, lifecycle, cached task identity, checklist or historical validation change. Historical `init supermax` titles/commit evidence remain unchanged. |
| TaskAdmin | Five tasks resolve: `master/1` and `master/5` remain `review`; `master/2`, `master/3`, `master/4` remain `done`. Seven script-owned task/tag/state YAML files are byte-identical. No task was executed or status updated. |
| Local history | All 32 original history/index/cache/editor-state files preserved; all 22 original index entries and Chat IDs/parent-child metadata remain unchanged. Original transcripts, capability hashes and authorization provenance were not renamed or rewritten. One new validation Chat adds one index entry; final total is 23. |
| External setup | No matching local Obsidian registration/alias or WSL Syncthing folder existed. No `ensure`, retargeting, forced scan, Bridge/network or other-device operation ran. |

## Validation

- Preconditions: primary Git checkout, destination absent, no target Neovim writer found, sufficient disk space. User-owned worktree changes were recorded before effects.
- Backup: 81 files / 20,855,585 bytes copied and SHA-256 verified; original histories and metadata remain recoverable externally. Opaque local `my_config.md` was preserved byte-for-byte, not read or normalized.
- Structure and references: required schema-v1 directories/indexes/logs exist; no active old root, `knowledge/` or root `raw/`. Reference-only documents equal pre-migration copies under only the approved root mapping; 165 migrated active references resolve. Retired-root prohibitions are checked as absent paths, not treated as broken links. Scoped first-party active-reference scan found no `.supermax/` paths; history, local private configuration, credential candidates, vendored/generated trees and unrelated tooling are excluded from that content scan.
- Metadata: actual runtime YAML parser confirms canonical keys, retained identity/version/creation fields and empty Ability state. Existing task YAML, other unmodified Vault content and preexisting JNI worktree bytes passed hash comparison.
- Cataloged ProjectAdmin Vault/sync `status` succeeds with primary ownership, retained IDs and canonical `.maxa` path. Sync remains unregistered. Obsidian graph resolution timed out after 15 seconds; graph readiness is false and unvalidated. No external setup was requested, so graph availability is not a migration completion gate.
- Actual target Neovim, launched from Xime: Maxa's history API loaded all 22 original Chats; `:MaxaHistory` displayed 22 visible rows. Opened the specific preexisting non-UTF8 record `20260914_160950_600_000002_cz4oo1` visibly as `maxa_ai`, original save ID, 655 in-memory messages, no request/tool running. Python strict UTF-8 decoding rejects this original file at byte offset 132358; Maxa's actual loader/open path accepts it. Original bytes were not repaired or rewritten.
- New actual `:Maxa` Chat: project rules loaded once, target cwd/root correct, `neovim` loaded via the real tool lifecycle, one authorized read-only Lua tool passed, and history saved under this project's `.maxa/history`. New save ID: `20261009_132057_758_000001_pk5i7b`; no error notifications. Old tasks/SubAgents were not auto-submitted or resumed.
- Validation-process shutdown updated one editor branch snapshot. That test-written snapshot was preserved privately and the pre-validation file restored; all original non-index history bytes remain unchanged. The original index entries remain exactly intact alongside the one new record. Validation Neovim exited normally.

## Recovery And History Use

Local-only private recovery owner: `${XDG_STATE_HOME:-$HOME/.local/state}/maxa/project-migrations/xime-20261009/`. `vault-before/` stores the verified pre-migration Vault, `state.json` owns hashes/user-change inventory, and `validation-written/` retains the validation-produced editor snapshot. Do not publish these private backups or interpret their capability records as current authorization.

Start Neovim from Xime and use `:MaxaHistory` to select old Chats. Their historical instructions/old paths remain evidence, not current Runtime contracts; use current `.maxa/AGENTS.md` and explicitly reload any required Ability when historical readiness/provenance is invalid. Restoring history does not recreate terminated requests or running SubAgents.

For rollback, stop target writers, preserve any later `.maxa/` writes separately, compare against `state.json`, and restore only this migration's effects from `vault-before/`. Never overwrite later user work, reset the JNI file to HEAD, or delete backups to obtain a clean scan. No external registration/service rollback is needed.

## Method

1. Inventory existing schema, user changes, history and writers; separate framework paths from stable IDs.
2. Verify private backup before moving the root.
3. Normalize only reviewed active references/configuration; retain history bytes and historical verdicts.
4. Validate in Neovim launched from the actual target project, not another process's project-bound history storage.
5. Compare original data and user edits after runtime observation; preserve validation-only editor side effects outside active state.

Routing: [[index]]. Project contract: [[../AGENTS]]. Existing business progress remains under TaskAdmin.
