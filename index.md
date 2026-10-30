# Xime Project Knowledge

Purpose: route Agents to the smallest project-local knowledge area needed for the current work.

## Entrypoints

- [`weave/index.md`](weave/index.md): compact, source-backed topic navigation; generated views do not override content authority.
- [`rules/index.md`](rules/index.md): complete project procedures and rule sources; not automatically active runtime rules.
- [`specs/index.md`](specs/index.md): behavior specifications and spec-driven change artifacts.
- [`inbox/index.md`](inbox/index.md): unreviewed captures and curation queue; new feedback uses anchored ZenNotes comments.
- [`attachments/index.md`](attachments/index.md): durable shared files without a more specific semantic owner.
- [`canvases/index.md`](canvases/index.md): JSON Canvas artifacts and their routing notes.
- [`reports/index.md`](reports/index.md): project-local migration and evidence records; not behavior specs or task execution state.
- `tasks/`: TaskAdmin-owned task files; load `task-admin` before task operations.
- `drafts/`: temporary, Git-ignored drafts; do not treat as durable knowledge.
- `translate-cache/`: generated translation/cache content; do not treat as source of truth.

## Routing Rules

1. Start with the category matching the current information need.
2. Follow direct child indexes rather than scanning the whole Vault.
3. Put uncategorized captures in `inbox/` and record curation actions in `inbox/log.md`.
4. Create optional root categories only when actual project content needs them; each new maintained root category requires `index.md` and `log.md`.
5. Do not create retired `.maxa/knowledge/` or root `raw/` paths.
