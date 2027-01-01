# Design: Edge Security & Optional `[auth]` Adoption Docs (`NPC-12.2`)

## Context & Producer Reference
- **Story**: `NPC-12` (Micro-wave 2 Option `(a)`, `depends_on=["NPC-12.1"]`)
- **Producer Reference (`producer_ref`)**:
  - `NPC-11.1` (`edge-security-rate-limiter-csrf-and-cookies`, `ARCHIVED`) in `npc-lib-fastapi-kit`
  - `NPC-12.1` (`optional-auth-extra-argon2id-and-audit-helpers`, `ARCHIVED`) in `npc-lib-fastapi-kit`
- **Governing Truth Sources**:
  - `npc-lib-fastapi-kit/openspec/specs/edge-security/spec.md`
  - `npc-lib-fastapi-kit/openspec/specs/optional-auth/spec.md`
  - `npc-lib-fastapi-kit/src/npc_lib_fastapi_kit/__init__.py` (42 exported symbols)
  - `npc-lib-fastapi-kit/README.md`

## Architectural & Editorial Decisions

### 1. Version Veracity (`[D1]`, `[Q5]`, `[Q6]`)
- **Library published tag**: `npc-lib-fastapi-kit` on `main` is currently tagged at `v2.1.0`; `NPC-11.1` and `NPC-12.1` are integrated in `develop` and ready for `release/v2.2.0` (`MINOR`).
  - The 8-library published catalog in `doc/README.md`, `doc/01_architecture/LIBS_SCOPE.md` (§2), `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` (§1), and `llms.txt` (§2) MUST keep `v2.1.0` as the currently published `main` tag.
  - `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` and `PHASE1_MIGRATION_GUIDE.md` (§3.2) MUST include an explicit SemVer impact table (`v2.1.0` → `v2.2.0`, `MINOR`, pending `release/v2.2.0`) plus the `[tool.uv.sources]` immutable SSH pin snippet declaring both `npc-lib-fastapi-kit[auth]` (`tag = "v2.2.0"`) and `npc-lib-output-kit` (`tag = "v0.2.0"` — or current published `main` tag).
- **Documentation repo version**: Under Gitflow (`[Q6]`) and SemVer (`[Q5]`), `NPC-12.2` declares `MINOR` expected impact on `feature/NPC-12.2-doc-edge-security-and-auth-primitives-adoption` without bumping `README.md` or `doc/README.md`; both stay at `0.6.0` until `release/v0.7.0`.

### 2. Editorial Rule: "Estado vigente, sin changelog acumulativo" (`[D1]`, `[A3]`)
- Living documents describe the current state only.
- Do NOT stack historical `**NPC-12.2**: ...` blocks inside table cells or sections.
- Do NOT reference fragile source line numbers (e.g., `file.py:42`); cite canonical symbol names from `npc_lib_fastapi_kit` only.

### 3. Domain Agnosticism & Consumer Matrix Isolation (`[D1]`)
- All API signatures, recipes, and configuration examples use strictly agnostic identifiers (`MYAPP_`, `https://app.example.com`, `session_id`, `my-service`).
- Consumer adoption mapping lives exclusively in a dedicated section of `doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`:
  - **`NPF` (`NPF-125`, `NPF-126`)**: explicitly respects `NPF [A1]` (core factory self-containment; adoption is opt-in or requires explicit ADR alignment rather than mandatory coupling).
  - **`OPENDATA` (`OPENDATA-37`, `OPENDATA-38`)**: direct adoption path for `BFF` / `svc` edge rate limiting, CSRF protection, `HttpOnly` cookies, production secret guards, and `[auth]` Argon2id verification (`env_prefix="OPENDATA_"`).
  - **`P12NT` (`P12NT-94`)**: adoption path during migration from legacy auth/edge logic (`env_prefix="P12NT_"`).

### 4. Exact 42-Symbol Surface (`npc_lib_fastapi_kit.__all__`)
1:1 parity mapping grouped by capability:
- **Base (`19` symbols, `v2.1.0`)**: `BaseServiceSettings`, `BodySizeLimitMiddleware`, `DomainError`, `Environment`, `ErrorCategory`, `ErrorResponse`, `HealthResponse`, `LogLevel`, `Page`, `PagedResponse`, `PaginationMeta`, `STANDARD_ERROR_RESPONSES`, `VersionResponse`, `create_app`, `error_responses`, `parse_cors_origins`, `service_settings_config`, `validate_http_url`, `validate_positive_finite_float`.
- **Edge Security (`15` symbols, `NPC-11.1`)**: `CookiePolicy`, `InMemoryRateLimitStore`, `RateLimitDecision`, `RateLimitPolicy`, `RateLimitStorePort`, `SameSite`, `clear_httponly_cookie`, `create_csrf_dependency`, `create_rate_limit_dependency`, `extract_client_ip`, `extract_request_origin`, `set_httponly_cookie`, `validate_auth_enabled_in_production`, `validate_production_secret`, `verify_csrf_origin`.
- **Optional `[auth]` & Zero-PII Audit (`8` symbols, `NPC-12.1`)**: `Argon2idPasswordVerifier`, `DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS`, `FORBIDDEN_AUDIT_FIELDS`, `InMemoryRevokedTokenStore`, `TokenRevocationStorePort`, `build_auth_audit_event`, `normalize_login_identifier`, `validate_argon2id_hash_format`.

## Target Files & Scope

| File | Action | Scope |
| :--- | :---: | :--- |
| `doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` | Create | Complete reference (`NPC-11.1` + `NPC-12.1`), 1:1 signatures, `asyncio.to_thread`, `trusted_proxies`, Zero-PII audit rules, SemVer `v2.1.0` → `v2.2.0` table, SSH `[tool.uv.sources]` snippet, agnostic recipes, consumer matrix (`NPF-125`/`126`, `OPENDATA-37`/`38`, `P12NT-94`). |
| `doc/01_architecture/LIBS_SCOPE.md` | Update | §4.2 `npc-lib-fastapi-kit`: update `In-Scope`, list all 42 symbols in `Superficie de API Pública`, refine `Out-of-Scope`. |
| `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` | Update | §3.2: add link to new guide, mention `[auth]` extra and `v2.2.0` `MINOR` capabilities + SemVer transition table while keeping `v2.1.0` in §1 catalog. |
| `llms.txt` | Update | `npc-lib-fastapi-kit` API summary and gotchas (`[auth]`, `asyncio.to_thread`, `trusted_proxies`, `httponly=True`, Zero-PII audit `session_id` safety) keeping `v2.1.0` tag with `v2.2.0` note. |
| `doc/GLOSSARY.md` | Update | Add `Primitivas de Seguridad de Borde`, `Extra Opcional [auth]`, `Evento de Auditoría Zero-PII`. |
| `README.md` | Update | Add link to `doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` (preserve `0.6.0`). |
| `doc/README.md` | Update | Add link under `Documentos Base` (preserve `0.6.0` and `v2.1.0` in catalog). |
| `doc/01_architecture/README.md` | Update | Add link under `Documentos de Arquitectura`. |

## Verification Plan (`[Q3]`)
1. Verify 1:1 parity of all 42 symbols and exact parameter signatures against `npc-lib-fastapi-kit/src/npc_lib_fastapi_kit/__init__.py` and source modules.
2. Verify 100% of relative Markdown links across all created/updated files resolve to existing files on disk.
3. Verify version veracity (`v2.1.0` in published 8-library catalog, `0.6.0` in `README.md` / `doc/README.md`) and absence of `**NPC-12.2**:` stacked history blocks or source line numbers.
