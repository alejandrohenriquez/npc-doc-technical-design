# Proposal: Edge Security & Optional `[auth]` Adoption Docs (`NPC-12.2`)

## Why
Con `NPC-11.1` (`edge-security-rate-limiter-csrf-and-cookies`) y `NPC-12.1` (`optional-auth-extra-argon2id-and-audit-helpers`) archivados en `npc-lib-fastapi-kit` (`develop`, listos para `release/v2.2.0`), la documentación viva de `npc-doc-technical-design` aún refleja únicamente las 19 primitivas base de `v2.1.0`. Como Change hermano Micro-ola 2 Opción `(a)` de la historia `NPC-12` (`depends_on=["NPC-12.1"]`), `NPC-12.2` documenta los 42 símbolos exportados, las guardas de borde, el extra opcional `[auth]` y la guía de adopción agnóstica con pines SemVer inmutables (`[D1]`, `[D2]`, `[Q2]`).

## What Changes
- Create `doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` covering `NPC-11.1` + `NPC-12.1` exact public signatures across all 42 exports, `asyncio.to_thread` guidance for Argon2id, `trusted_proxies` behavior, Zero-PII audit allowlist/forbidden fields, SemVer `v2.1.0` → `v2.2.0` (`MINOR`) table, immutable SSH `[tool.uv.sources]` snippet (`npc-lib-fastapi-kit[auth]` + `npc-lib-output-kit`), 100% agnostic examples (`MYAPP_`, `https://app.example.com`), and a separate consumer adoption matrix (`NPF-125`/`NPF-126` respecting `NPF [A1]`, `OPENDATA-37`/`OPENDATA-38`, `P12NT-94`).
- Update `doc/01_architecture/LIBS_SCOPE.md` (§4.2 `npc-lib-fastapi-kit`: `In-Scope`, `Superficie de API Pública` with all 42 symbols, and refined `Out-of-Scope`).
- Update `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` (§3.2: link to the new adoption guide, mention `[auth]` extra and `v2.2.0` `MINOR` capabilities, while keeping `v2.1.0` as the currently published `main` tag in the 8-library catalog).
- Update `llms.txt` (API and gotchas for `npc-lib-fastapi-kit`: `[auth]`, `asyncio.to_thread`, `trusted_proxies`, `httponly=True`, Zero-PII audit `session_id` rule).
- Update `doc/GLOSSARY.md` (`Primitivas de Seguridad de Borde`, `Extra Opcional [auth]`, `Evento de Auditoría Zero-PII`).
- Update `README.md`, `doc/README.md`, and `doc/01_architecture/README.md` with links to `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` while keeping document version `0.6.0` until `release/v0.7.0`.

## Branch & SemVer Impact
- **Story**: `NPC-12` (`depends_on=["NPC-12.1"]`, Micro-wave 2 Option `(a)`)
- **Gitflow branch**: `feature/NPC-12.2-doc-edge-security-and-auth-primitives-adoption` (from `develop`)
- **Expected SemVer impact (`[Q5]`)**: `MINOR` (no bump on `feature/*`; `README.md` and `doc/README.md` stay at `0.6.0` until `release/v0.7.0`).
- **Editorial rule**: *"Estado vigente, sin changelog acumulativo"* — no stacked `**NPC-12.2**: ...` history blocks or fragile line numbers; canonical symbol names only.

## Principles Applied
`[D1]`, `[D2]`, `[A1]`, `[A3]`, `[A5]`, `[A6]`, `[S1]`, `[S2]`, `[S6]`, `[S7]`, `[Q1]`, `[Q2]`, `[Q3]`, `[Q4]`, `[Q5]`, `[Q6]`

## Capabilities

### New Capabilities
- `edge-security-and-auth-docs`: Living architecture reference, scope alignment, AI quick-reference, glossary definitions, and consumer adoption guide for `npc-lib-fastapi-kit` edge security and optional `[auth]` primitives.
