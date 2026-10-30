# Xime

> Maxa project-level supplemental rules. Priority is lower than the main system prompt, Ability Gate, tool-safety rules, and loaded Ability instructions.

## Project Scope

- Purpose: develop Xime, an Android input method based on Rime with first-party Lua plugin support and a wireless-import web client.
- Ownership boundary: Android application code, native Rime integration, plugin SDK/runtime, bundled plugins, web client, build logic, tests, and project documentation in this repository.

## Project Root: `<project_dir>`

- Treat the Git top-level directory as `<project_dir>`; do not hardcode a private absolute path in shared artifacts.

## Repository Map And Agent Routing

| Area | Inspect when | Source of truth / boundary |
| --- | --- | --- |
| `settings.gradle.kts`, `build.gradle.kts`, `gradle/libs.versions.toml`, `gradle.properties` | Resolving modules, Gradle plugins, dependency versions, or global build settings | Gradle workspace and version configuration |
| `app/` | Changing the Android IME, UI, services, persistence, or native integration | `app/build.gradle.kts`, `app/src/main/AndroidManifest.xml`, `app/src/main/java/`, and `app/src/main/jni/`; `app/build/` is generated |
| `plugin-core/` | Changing plugin APIs or shared plugin contracts | `plugin-core/build.gradle.kts` and `plugin-core/src/main/` |
| `plugins/` | Changing bundled Lua plugins | Each plugin's `manifest.yaml` and owned source files; package through `scripts/build-plugins.sh` |
| `web/` | Changing the wireless-import web client | `web/package.json`, `web/src/`, and `web/vite.config.js`; `web/dist/` is generated |
| `justfile`, `scripts/`, `run_tests.sh` | Discovering project automation and validation entrypoints | Prefer matching Just recipes; inspect scripts before running or changing them |
| `app/src/main/jni/librime*`, `app/src/main/jni/snappy`, `app/src/main/assets/rime` | Working on vendored native/Rime content | Git submodules declared by `.gitmodules`; do not treat them as ordinary generated files or rewrite casually |
| `docs/`, `README*.md`, `CONTRIBUTING.md` | Confirming public behavior or contributor-facing contracts | Keep documentation aligned with implemented behavior when the requested change affects those contracts |

## Environment And Stack

- Android application written in Kotlin with Jetpack Compose, Gradle Kotlin DSL, Java/JVM 17, Android SDK, NDK, and CMake.
- Main Android module: `:app`; plugin API module: `:plugin-core`.
- Native input engine integration uses Rime and Git submodules under `app/src/main/jni/` and `app/src/main/assets/rime`.
- Bundled plugins are Lua packages; the wireless-import client under `web/` uses React, Vite, and Tailwind CSS.

## Commands And Validation

- Before shell commands, follow the current session Justfile check rules. The repository `justfile` currently exposes `build-release-arm64`; use `just --summary` to discover current recipes.
- Android tests: `./run_tests.sh` or the closest targeted Gradle test task documented by that script.
- After every modification, run `just build-release-arm64` and provide the resulting installable ARM64 Release APK for user testing: `app/build/outputs/apk/release/Xime-2.8.0-arm64-v8a.apk` (the filename follows `versionName`). Debug APKs and compile-only checks do not replace this delivery build. If it fails, report the blocker; do not claim the APK is ready or install it automatically.
- Lua plugin packages: `bash scripts/build-plugins.sh`.
- Web client: run `npm run build` from `web/` after dependency installation.
- After modifying behavior-affecting artifacts, run the closest relevant existing validation. Do not report unvalidated changes as complete.

## Execution Boundaries

- Preserve user-owned worktree changes and inspect relevant callers and shared boundaries before editing.
- Do not inspect or expose signing credentials. `app/keystore.properties` is local signing configuration, not shared source.
- Treat Git submodule contents and generated paths such as `**/build/` and `web/dist/` according to their ownership; change source/config rather than generated output unless the task explicitly requires artifacts.
- `.maxa/tasks/`: TaskAdmin internal storage. Load `task-admin` before task operations.
- `.maxa/drafts/`: temporary draft directory. It is not durable knowledge, task progress, or runtime source storage.
- `.maxa/`: project knowledge Vault. Read through the entry chain below; do not write task state or temporary logs into knowledge notes.

## Project Knowledge Vault

- External Vault ownership follows `project-admin`: only Git's verified primary checkout or an independent non-Git project may explicitly bind/use its ZenNotes service. Linked Worktrees keep local `.maxa/` files but do not perform external operations or redirect to the primary Vault. Explicit setup must not silently retarget conflicts.
- `.maxa/` is an independent project-local ZenNotes Vault. Required initialized zones are `inbox/`, `specs/`, `weave/`, `tasks/`, `drafts/`, `translate-cache/`, `attachments/`, and `canvases/`. Content procedures belong to `rules/`; weave holds derived navigation, not executable authority.
- Start retrieval at `.maxa/index.md`, then follow the smallest relevant category index. Capture review starts at `.maxa/inbox/index.md`; new feedback uses anchored ZenNotes comments under `project-admin`.
- Do not create `.maxa/knowledge/` or root `raw/`. Create optional categories such as `ideas/`, `reports/`, `research/`, or `rules/` only when actual project content needs them.
- `project-admin` owns ZenNotes setup, dispatch, and exclusions. Ordinary project operations do not register Obsidian/Syncthing or force scans; legacy unregistration requires the explicit versioned upgrade workflow.

## Project Knowledge And Source Entrypoints

- L0: `.maxa/AGENTS.md`
- L1: `.maxa/index.md`
- L1/L2: `.maxa/weave/index.md`, `.maxa/rules/index.md`, `.maxa/specs/index.md`; capture/review: `.maxa/inbox/index.md`
- L2: child indexes and selected notes under maintained categories
- Retired: `.maxa/wiki/`, `.maxa/knowledge/`, and root `raw/`

## Update Rules

- Update this file only when stable project scope, routing, source-of-truth files, commands, validation, or governance boundaries change.
- Verify new claims against current manifests, build files, scripts, and indexes; use `to be inspected` instead of guessing.
- Keep this file concise and Agent-facing. Store task progress, drafts, research bodies, and one-off logs in their owning workflows or Vault zones.
