# migration-guide-and-aead-adr Specification

## Purpose

TBD - created by archiving change update-migration-guide-and-aead-adr. Update Purpose after archive.

## Requirements

### Requirement: Complete 8-library catalog and migration documentation
`npc-doc-technical-design` SHALL document all 8 published `npc-lib-*` libraries with exact pinned SemVer tags, current `main` commits, and adoption examples including `trace_context_scope` (`npc-lib-observability v0.3.0`), `validate_outbound_url` (`npc-lib-web-client v0.7.0`), `npc-lib-output-kit v0.2.0` / `npc-lib-fastmcp-kit v0.1.0`, `npc-lib-messaging v0.1.1`, and `npc-lib-model-client v0.2.1`.

#### Scenario: Consistent versions and valid relative links
- **WHEN** documentation files are validated across `llms.txt`, `README.md`, `doc/README.md`, `doc/GLOSSARY.md`, and `doc/01_architecture/*.md`
- **THEN** every relative Markdown link resolves to an existing file and all 8 library versions match their published Git tags.

### Requirement: Formal ADR-001 for AEAD secret encryption deferral
`npc-doc-technical-design` SHALL publish `doc/01_architecture/ADR_001_AEAD_SECRET_ENCRYPTION.md` recording the `[A3]` decision to defer creating a shared `MultiFernet` AEAD library or extra until a third independent consumer project is confirmed.

#### Scenario: ADR traceability and invariants
- **WHEN** an engineer reviews `ADR-001`
- **THEN** it documents context, accepted decision, alternatives evaluated, re-evaluation triggers, and mandatory invariants for local implementations.
