# Proposal: Update 8-Library Migration Guide and Add ADR-001 (AEAD Secret Encryption)

## Why
`PHASE1_MIGRATION_GUIDE.md` still reflects only the initial 4 Phase-1 libraries and stale versions (`npc-lib-fastapi-kit v2.0.2`). Meanwhile, `npc-lib-observability v0.3.0`, `npc-lib-web-client v0.7.0`, `npc-lib-output-kit v0.2.0`, `npc-lib-fastmcp-kit v0.1.0`, `npc-lib-messaging v0.1.1`, and `npc-lib-model-client v0.2.1` are now published. Additionally, the cross-project audit identified repeated local `MultiFernet` AEAD encryption helpers (`NPF`, `OPENDATA`), which requires a formal ADR recording the `[A3]` decision to defer a shared library/extra until a third consumer project is confirmed.

## What Changes
- Create `doc/01_architecture/ADR_001_AEAD_SECRET_ENCRYPTION.md` deferring shared `MultiFernet` AEAD encryption until a 3rd independent consumer project appears.
- Update `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` to cover all 8 published `npc-lib-*` libraries with exact pinned SSH tags, `main` commits, new `trace_context_scope` and `validate_outbound_url` examples, `output-kit`/`fastmcp-kit` migration, Phase 2 recipes, and fix the stale `#fase-2-diferida` anchor.
- Synchronize version references and cross-links across `llms.txt`, `doc/README.md`, `doc/01_architecture/README.md`, `doc/01_architecture/LIBS_SCOPE.md`, and `doc/01_architecture/LIBS_CROSS_PROJECT_OPPORTUNITIES.md`.

## Non-Goals
- No code changes in any `npc-lib-*` repository.
- No creation of `npc-lib-crypto-kit` or `[crypto]` extra.
