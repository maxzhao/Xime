# Specifications

Purpose: route to independently readable behavior contracts. Formal owners contain behavior and material coverage limits; operation tasks/logs own execution evidence.

## Current Owners

- [`arm64-release-build/spec.md`](arm64-release-build/spec.md): draft engineering contract for `xime.abi`, local ARM64 assembly, artifact discovery, signature verification and digest reporting; fork publication is a separate rule source.
- [`extension-dictionaries/spec.md`](extension-dictionaries/spec.md): normative weighted Pinyin/unweighted Wubi aggregation, base candidate priority, synchronized regeneration and deployment rollback contract; real-device collision coverage remains limited.
- [`extension-dictionary-management/spec.md`](extension-dictionary-management/spec.md): draft catalog/download/enable/disable/delete and settings contract; deployment precedes enabled-ID persistence, and rollback convergence is not guaranteed.
- [`ime-session-lifecycle/spec.md`](ime-session-lifecycle/spec.md): draft new-target vs same-target restart, clipboard initialization and cleanup contract; dedicated restart/focus device validation remains missing.
- [`physical-keyboard-input/spec.md`](physical-keyboard-input/spec.md): draft key translation, authoritative routing, candidate/voice shortcuts and compact UI contract; device coverage gaps remain.
- [`voice-input-host-compatibility/spec.md`](voice-input-host-compatibility/spec.md): normative `TYPE_NULL` floating preview, raw pause/explicit-stop commit, deduplication and terminal-safe text contract; other raw-host compatibility is not individually proven.
- [`wubi-pinyin-input/spec.md`](wubi-pinyin-input/spec.md): normative first-use/remembered mode, full/fuzzy Pinyin continuation priority over exact-Wubi auto-commit, candidate annotation and composition editing contract.

## Proposed Changes

- [`preserve-hardware-key-events`](changes/preserve-hardware-key-events/proposal.md): English physical-key passthrough and paired event streams implemented with Chinese IME routing retained; ARM64 Debug build and focused existing checks passed. Actual device/host acceptance pending; the existing owner is not yet superseded.

## Maintenance

- Unvalidated changes remain in their change workspace until implementation and required acceptance converge.
- Update current owner routing here; record lifecycle/migration history in [`log.md`](log.md), not in formal spec bodies.
