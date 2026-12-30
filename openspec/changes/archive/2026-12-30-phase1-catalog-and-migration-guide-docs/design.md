# Design: Catálogo Fase 1 y Guía de Migración (`NPC-6.1`)

- **Principios constitucionales**: `[D1]`, `[D2]`, `[A2]`, `[A3]`, `[A7]`, `[S1]`, `[Q1]`, `[Q5]`, `[Q6]`.
- **Impacto SemVer**: `MINOR` (pre-`1.0.0`, incremento diferido a `release/v0.2.0`).

## Estructura Documental

1. **Nuevo documento normativo/operativo**: `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md`
   - **§1 Catálogo Publicado Fase 1**: tabla con versión (`v0.2.0`, `v2.0.0`, `v0.5.0`, `v0.3.0`), commit en `main`, paquete Python, cobertura verificada, extras y estado de workflow `.github/workflows/semver.yml` (tag idempotente en `main`, sin `python-semantic-release`).
   - **§2 Instalación Determinista con `uv`**: snippet canónico `pyproject.toml` (`dependencies` + `[tool.uv.sources]` por `tag = "vX.Y.Z"` sobre SSH `git@github.com:alejandrohenriquez/npc-lib-*.git`) y nota sobre `npc-lib-persistence[sqlmodel]` vs núcleo SQLAlchemy 2.x puro.
   - **§3 Guía de Migración por Librería (`p12nt-lib-*` → `npc-lib-*`)**:
     - `p12nt-lib-observability` → `npc-lib-observability` (`v0.2.0`): imports, `trace_id`/`span_id`, `install_log_redaction`, `safe_log_extra`.
     - `p12nt-lib-fastapi-kit` + `p12nt-lib-settings` → `npc-lib-fastapi-kit` (`v2.0.0`): `BaseServiceSettings`, `service_settings_config(env_prefix=...)`, `cors_origins=None` fail-fast, 422 sanitizado, `readiness_check`, `version`, `max_body_bytes`.
     - `p12nt-lib-web-client` → `npc-lib-web-client` (`v0.5.0`): `env_prefix` explícito (sin `P12NT_` hardcodeado), `OPENAPI_URL` opcional, `headers` por llamada, 204 y paginación `data`+`meta`.
     - `p12nt-lib-persistence` → `npc-lib-persistence` (`v0.3.0`): núcleo SQLAlchemy 2.x + extra opcional `[sqlmodel]`, `transaction()`, `read_only`, `ready(timeout=...)`, `is_unique_violation`, `ensure_utc`/`to_naive_utc`, sin DDL en *lifespan*.
   - **§4 Adopción por Proyecto Consumidor y Plan de Retiro de `p12nt-lib-*`**:
     - `P12NT`: secuencia por olas (`lib` sin deps → `fastapi-kit` → servicios/BFFs), retiro de `p12nt-lib-settings` y `p12nt-lib-*` solo con 0 consumidores activos (`[D2]`).
     - `OPENDATA`: adopción selectiva directa en servicios Python `>=3.12` sin arrastrar `sqlmodel`.
     - `NPF`: respeto a autonomía autocontenida (`NPF [A1]`), adopción futura únicamente bajo ADR explícito.
   - **§5 Gobernanza de Versiones y Exclusión de Plantillas (`[A7]`)**: resumen del estándar `.github/workflows/semver.yml` y no-uso de plantillas Copier ni `python-semantic-release`.
2. **Actualización de índices existentes**:
   - `README.md`: añadir enlace a `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md`.
   - `doc/README.md`: incluir enlace en `Documentos Base` y añadir columna de `Versión publicada` en la tabla `Fase 1 (activa)`.
   - `doc/01_architecture/README.md`: actualizar paso 2 de la estrategia de migración con las versiones reales publicadas y enlazar `PHASE1_MIGRATION_GUIDE.md`.
   - `doc/01_architecture/LIBS_SCOPE.md`: añadir columna de versión publicada en §2 y actualizar nota de estado de ejecución (`NPC-2`..`NPC-5` promovidas en `main` con `semver.yml`).

## Verificación

- `openspec validate phase1-catalog-and-migration-guide-docs --strict` en verde.
- Script de verificación de enlaces relativos Markdown (`0` enlaces rotos en todo el repositorio).
- Verificación de ausencia de `npc-template-*` como entregable activo o `python-semantic-release` como mecanismo activo.
- Sincronización verificada en `npf-wrk-core-manager` (`POST :6001/sync`) antes y después de `openspec archive`.
