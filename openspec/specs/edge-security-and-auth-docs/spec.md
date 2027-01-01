# edge-security-and-auth-docs Specification

## Purpose

TBD - created by archiving change doc-edge-security-and-auth-primitives-adoption. Update Purpose after archive.

## Requirements

### Requirement: Adoption Guide Document (`EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`)
`npc-doc-technical-design` SHALL publish `doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` documenting exact 1:1 signatures for all 23 `NPC-11.1` and `NPC-12.1` primitives, `asyncio.to_thread` execution for `Argon2idPasswordVerifier`, `trusted_proxies` right-to-left resolution, Zero-PII audit allowlist rules, SemVer `v2.1.0` to `v2.2.0` impact, immutable SSH `[tool.uv.sources]` pins, agnostic `MYAPP_` examples, and a separate consumer matrix.

#### Scenario: Complete signature and usage parity with archived producer specs
- **GIVEN** `npc-lib-fastapi-kit` archived specs (`edge-security` and `optional-auth`) and `src/npc_lib_fastapi_kit/__init__.py`
- **WHEN** an engineer reads `doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`
- **THEN** every documented signature, parameter default, `asyncio.to_thread` pattern, `trusted_proxies` CIDR behavior, and `DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS` / `FORBIDDEN_AUDIT_FIELDS` invariant matches the library implementation 1:1

#### Scenario: Domain agnosticism and consumer adoption matrix separation
- **GIVEN** `[D1]` domain-agnosticism rules and `NPF [A1]` self-containment constraints
- **WHEN** `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` is inspected
- **THEN** all API code examples use `MYAPP_` and `https://app.example.com`, while a dedicated adoption matrix maps `NPF-125`/`NPF-126` (noting `NPF [A1]`), `OPENDATA-37`/`OPENDATA-38`, and `P12NT-94` with immutable `[tool.uv.sources]` pins for `npc-lib-fastapi-kit[auth]` and `npc-lib-output-kit`

### Requirement: Scope Specification Update (`LIBS_SCOPE.md` §4.2)
`doc/01_architecture/LIBS_SCOPE.md` §4.2 (`npc-lib-fastapi-kit`) SHALL document all 42 `__all__` symbols in `Superficie de API Pública`, include rate limiting, CSRF origin verification, `HttpOnly` cookie helpers, fail-fast production guards, and optional `[auth]` primitives in `In-Scope`, and refine `Out-of-Scope` to distinguish shared primitives from consumer-owned JWT, RBAC, and distributed stores.

#### Scenario: All 42 public root exports reflected in `LIBS_SCOPE.md`
- **GIVEN** `npc_lib_fastapi_kit.__all__` exports 42 ASCII-sorted symbols
- **WHEN** §4.2 of `doc/01_architecture/LIBS_SCOPE.md` is inspected
- **THEN** every one of the 42 symbols appears in `Superficie de API Pública` with accurate layer and role, and `Out-of-Scope` excludes only consumer-specific JWT/OAuth2 flows, RBAC policies, and distributed Redis/DB stores

### Requirement: Migration Guide and Published Tag Veracity (`PHASE1_MIGRATION_GUIDE.md`)
WHILE `npc-lib-fastapi-kit` `main` remains tagged at `v2.1.0`, `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` SHALL keep `v2.1.0` in the 8-library published catalog, document the SemVer `v2.1.0` to `v2.2.0` (`MINOR`, pending `release/v2.2.0`) transition in §3.2, mention the optional `[auth]` extra, and link to `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`.

#### Scenario: Published tag veracity alongside `v2.2.0` readiness
- **GIVEN** `v2.1.0` is the latest Git tag on `npc-lib-fastapi-kit` `main` and `NPC-11.1`/`NPC-12.1` are merged on `develop`
- **WHEN** a reader inspects section 1 and section 3.2 of `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md`
- **THEN** section 1 lists `v2.1.0` as the published `main` tag, section 3.2 explicitly states the `v2.1.0` to `v2.2.0` (`MINOR`) scope and `[auth]` extra, and the relative link to `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` resolves

### Requirement: AI Quick-Reference Update (`llms.txt`)
`llms.txt` SHALL update the `npc-lib-fastapi-kit` section to document edge security and optional `[auth]` APIs and gotchas (`[auth]` extra, `asyncio.to_thread` for Argon2id, `trusted_proxies` right-to-left evaluation, `httponly=True` enforcement, and opaque `session_id` only in Zero-PII audit metadata) while preserving `v2.1.0` as the pinned `main` tag with an explicit `v2.2.0` note.

#### Scenario: AI agent checks `npc-lib-fastapi-kit` capabilities and gotchas
- **WHEN** an AI agent reads `llms.txt`
- **THEN** it finds the pinned `v2.1.0` tag in `[tool.uv.sources]`, a clear `v2.2.0` (`[auth]`) readiness note, and all five edge-security and Argon2id/audit gotchas without consumer-specific prefixes

### Requirement: Glossary, Navigation Indexes, and Editorial Governance
`doc/GLOSSARY.md` SHALL define `Primitivas de Seguridad de Borde`, `Extra Opcional [auth]`, and `Evento de Auditoría Zero-PII`; `README.md`, `doc/README.md`, and `doc/01_architecture/README.md` SHALL link to `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` while keeping doc version `0.6.0` on `feature/*` until `release/v0.7.0`, without stacked `**NPC-12.2**: ...` history blocks or line-number citations.

#### Scenario: Link integrity, glossary completeness, and version freeze on `feature/*`
- **WHEN** all modified Markdown files in `npc-doc-technical-design` are validated
- **THEN** 100% of relative Markdown links resolve to existing files, the three new glossary terms appear in `doc/GLOSSARY.md`, `README.md` and `doc/README.md` remain at `0.6.0`, and zero `**NPC-12.2**:` changelog blocks or source line numbers appear
