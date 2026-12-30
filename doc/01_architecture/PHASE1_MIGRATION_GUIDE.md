# Catálogo Fase 1 y Guía de Migración — Librerías `npc-lib-*`

> **Proyecto**: NP Common (`NPC`)
> **Historia / Change**: `NPC-6` / `NPC-6.1` (`phase1-catalog-and-migration-guide-docs`)
> **Constitución vigente**: [`npc-doc-constitution/CONSTITUTION.md`](../../../npc-doc-constitution/CONSTITUTION.md) (`v2.0.0`)
> **Cuenta GitHub canónica**: `https://github.com/alejandrohenriquez/npc-*`
> **Alcance**: Catálogo de versiones promovidas de Fase 1 para las 4 librerías Python compartidas (`npc-lib-*`), guía de migración desde `p12nt-lib-*` (incluida la absorción de `p12nt-lib-settings`) y criterios verificables para su retiro gradual. Las plantillas Copier (`npc-template-*`) están formalmente retiradas (`[A7]`).

---

## 1. Catálogo Publicado — Fase 1 (`main`)

Todas las librerías cumplen `requires-python = ">=3.12"` (`[A3]`), `__all__` explícito + `py.typed` (`[D2]`), cero lectura implícita de `.env` (`[S1]`), cero acoplamiento a consumidores (`[D1]`), `uv_build`, `uv.lock` determinista (`uv-audit` 0 CVEs) y CI idempotente `.github/workflows/semver.yml` sin `python-semantic-release` (`[A7]`, `[Q5]`).

| Repositorio | Paquete Python | Historia | Versión publicada | Commit `main` | Cobertura `pytest` | Extras opcionales |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`npc-lib-observability`** | `npc_lib_observability` | `NPC-2` (`DONE`) | **`0.2.2`** (`v0.2.2`) | `e4d9517` | `100.00%` (32 tests) | — |
| **`npc-lib-fastapi-kit`** | `npc_lib_fastapi_kit` | `NPC-3` (`DONE`) | **`2.0.2`** (`v2.0.2`) | `59667a0` | `98.06%` (59 tests) | Opcional en runtime: `npc-lib-observability` |
| **`npc-lib-web-client`** | `npc_lib_web_client` | `NPC-4` (`DONE`) | **`0.5.2`** (`v0.5.2`) | `d41f002` | `96.89%` (159 tests) | — |
| **`npc-lib-persistence`** | `npc_lib_persistence` | `NPC-5` (`DONE`) | **`0.3.2`** (`v0.3.2`) | `06e7e2d` | `95.04%` (34 tests) | `[sqlmodel]` (`sqlmodel` + `pydantic`) |

> **Disciplina de versionado (`[Q5]`)**: Las librerías pre-`1.0.0` aplican `0.MINOR.PATCH` (`0.2.0`, `0.5.0`, `0.3.0`); `npc-lib-fastapi-kit`, que partió desde `1.0.0`, incrementó `MAJOR` a `2.0.0` por el renombrado *breaking* de paquete (`p12nt_lib_fastapi_kit` → `npc_lib_fastapi_kit`).

---

## 2. Instalación Determinista con `uv` (Tags Inmutables sobre SSH)

Los proyectos consumidores instalan las librerías fijando tags SemVer inmutables `vX.Y.Z` (nunca `branch = "main"` en producción, `[S7]`):

```toml
[project]
requires-python = ">=3.12"
dependencies = [
    "npc-lib-observability",
    "npc-lib-fastapi-kit",
    "npc-lib-web-client",
    # Usar "npc-lib-persistence" para SQLAlchemy 2.x Async puro,
    # o "npc-lib-persistence[sqlmodel]" si el servicio usa SQLModel.
    "npc-lib-persistence[sqlmodel]",
]

[tool.uv.sources]
npc-lib-observability = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-observability.git", tag = "v0.2.2" }
npc-lib-fastapi-kit = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-fastapi-kit.git", tag = "v2.0.2" }
npc-lib-web-client = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-web-client.git", tag = "v0.5.2" }
npc-lib-persistence = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-persistence.git", tag = "v0.3.2" }
```

> **CI con repositorios privados**: usar `actions/create-github-app-token@v2` (`vars.NPC_LIBS_APP_ID`, `secrets.NPC_LIBS_APP_PRIVATE_KEY`, `owner: alejandrohenriquez`) + `git config --global url....insteadOf` (ver [`../../llms.txt`](../../llms.txt)).

---

## 3. Guía de Migración desde `p12nt-lib-*` hacia `npc-lib-*`

### 3.1 `p12nt-lib-observability` → `npc-lib-observability` (`v0.2.0`)

- **Cambio de paquete**: `p12nt_lib_observability` → `npc_lib_observability`.
- **Nuevas capacidades incorporadas (Ola 1 + Ola 2)**:
  - `TraceContext` y `parse_traceparent` exponen `trace_id` y `span_id` en el filtro de logging (`TraceContextFilter`) además de `traceparent`.
  - Redacción defensiva de secretos/PII en logs (`[S1]`, `[S6]`): `sanitize_text`, `SanitizingLogFilter` e `install_log_redaction`.
  - Sanitización de atributos `extra` en logs estructurados: `BASE_ALLOWED_LOG_FIELDS`, `build_safe_log_extra`, `safe_log_extra`.
- **Ejemplo de migración**:

```python
# Antes
from p12nt_lib_observability import TraceContextMiddleware, configure_logging

# Después
from npc_lib_observability import (
    TraceContextMiddleware,
    configure_logging,
    install_log_redaction,
    safe_log_extra,
)

configure_logging(level="INFO")
install_log_redaction(("httpx", "httpcore"))
```

---

### 3.2 `p12nt-lib-fastapi-kit` + `p12nt-lib-settings` → `npc-lib-fastapi-kit` (`v2.0.0`)

- **Cambio de paquete y absorción (`[A3]`)**:
  - `p12nt_lib_fastapi_kit` → `npc_lib_fastapi_kit`.
  - `p12nt-lib-settings` se **elimina** de `dependencies` y `[tool.uv.sources]`; su funcionalidad queda absorbida por `BaseServiceSettings`, `service_settings_config`, `Environment`, `LogLevel` y validadores (`parse_cors_origins`, `validate_http_url`, `validate_positive_finite_float`).
- **Cambios *breaking* y mejoras clave**:
  - **Sin prefijo hardcodeado ni lectura implícita de `.env` (`[D1]`, `[S1]`)**: toda subclase declara `model_config = service_settings_config(env_prefix="MI_PREFIJO_")` (si el desarrollo local requiere `.env`, el servicio lo carga explícitamente en su entrypoint, nunca dentro de la librería).
  - **CORS seguro por defecto (`[S2]`)**: `create_app(..., cors_origins=None)` no habilita CORS abierto; rechaza `allow_credentials=True` combinado con `"*"` en modo *fail-fast*.
  - **Validación `422` sanitizada (`[S1]`)**: el handler de `RequestValidationError` no expone `input` crudo ni valores potencialmente secretos en la respuesta.
  - **Observabilidad y borde (`[S4]`, `[S6]`)**: `create_app` admite `readiness_check`, `version` (endpoint `/version` con `VersionResponse`) y `max_body_bytes` (`BodySizeLimitMiddleware`).
- **Ejemplo de migración**:

```python
# Antes
from p12nt_lib_settings import SettingsBase
from p12nt_lib_fastapi_kit import create_app, DomainError, ErrorCategory

# Después
from npc_lib_fastapi_kit import (
    BaseServiceSettings,
    DomainError,
    ErrorCategory,
    create_app,
    service_settings_config,
)

class ServiceSettings(BaseServiceSettings):
    model_config = service_settings_config(env_prefix="P12NT_")

settings = ServiceSettings()
app = create_app(
    title="Academic Service",
    version="0.6.0",
    cors_origins=settings.cors_origins,
    max_request_body_bytes=1_048_576,
)
```

---

### 3.3 `p12nt-lib-web-client` → `npc-lib-web-client` (`v0.5.0`)

- **Cambio de paquete**: `p12nt_lib_web_client` → `npc_lib_web_client`.
- **Cambios *breaking* y mejoras clave**:
  - **`env_prefix` explícito (`[D1]`, `[S1]`)**: se eliminó el literal `P12NT_` hardcodeado en la resolución de URLs; pasar `env_prefix="P12NT_"` (u `"OPENDATA_"`, etc.) al cargar la configuración o instanciar el cliente.
  - **`<PREFIX><SERVICE>_OPENAPI_URL` opcional por defecto**: no falla en arranque cuando un servicio externo no expone esquema OpenAPI público.
  - **Ergonomía HTTP y paginación**: soporte de `headers` por llamada, respuestas `204 No Content`, y `PagedResponseStrategy` compatible con respuestas `data`+`meta` además de `items`.
  - **Compatibilidad con `web_client.yaml`**: preserva la estructura YAML indexada por `npf-wrk-core-manager`.
- **Ejemplo de migración**:

```python
# Antes
from p12nt_lib_web_client import create_web_client, load_config

# Después
from npc_lib_web_client import create_web_client, load_config

config = load_config("web_client.yaml", env_prefix="P12NT_")
client = create_web_client(config)
```

---

### 3.4 `p12nt-lib-persistence` → `npc-lib-persistence` (`v0.3.0`)

- **Cambio de paquete**: `p12nt_lib_persistence` → `npc_lib_persistence`.
- **Cambios *breaking* y mejoras clave**:
  - **Extra opcional `[sqlmodel]` (`[A3]`)**: el núcleo depende únicamente de SQLAlchemy 2.x Async + `asyncpg` + `greenlet` (con `SQLAlchemyTimestampMixin`). Los servicios que usan SQLModel declaran `npc-lib-persistence[sqlmodel]` y siguen usando `TimestampMixin`.
  - **Transacciones, modo solo lectura y resiliencia (`[A6]`)**: `Database` incorpora `transaction()`, `read_only` y `ready(timeout=...)` para readiness probes (`/ready`).
  - **Utilidades comunes**: `is_unique_violation`, `ensure_utc`, `to_naive_utc`, `generate_id` (`MAX_INTEGER`, `MAX_BIGINT`) y `async_init_db` fuera de banda (nunca DDL en `lifespan_database`, `[S3]`).
- **Ejemplo de migración**:

```python
# Antes
from p12nt_lib_persistence import Database, TimestampMixin, async_init_db

# Después (SQLModel)
from npc_lib_persistence import (
    Database,
    TimestampMixin,
    async_init_db,
    is_unique_violation,
)

# Después (SQLAlchemy 2.x puro, sin extra [sqlmodel])
from npc_lib_persistence import (
    Database,
    SQLAlchemyTimestampMixin,
    ensure_utc,
    is_unique_violation,
)
```

---

## 4. Plan de Adopción por Ecosistema y Retiro Gradual de `p12nt-lib-*`

### 4.1 Estrategia por proyecto consumidor

| Proyecto | Estrategia recomendada | Restricciones constitucionales |
| :--- | :--- | :--- |
| **`P12NT` (`proyecto-12nt`)** | Migración por olas: (1) servicios piloto (`svc-gov-*` / `bff-*`) reemplazando `p12nt-lib-*` y eliminando `p12nt-lib-settings`; (2) resto de servicios `svc`/`bff`/`api-gateway`; (3) validar `uv lock --check` y `pytest >=90%` en cada repo. | Mantener `env_prefix="P12NT_"` explícito; usar `npc-lib-persistence[sqlmodel]` en servicios SQLModel; migrar en ramas `feature/*` (`[Q6]`). |
| **`OPENDATA` (`opendata`)** | Adopción directa *greenfield* en servicios Python `>=3.12` (`opendata-bff-monitor`, `opendata-svc-chilecompra-ingestor`) con `env_prefix="OPENDATA_"` y `npc-lib-persistence` sin extra `[sqlmodel]`. | Cero lectura implícita de `.env` (`[S1]`); compatibilidad con `Python >=3.12` (`[A3]`). |
| **`NPF` (`np-factory`)** | **Sin adopción obligatoria**: `npf-*` permanece 100% autocontenido por `NPF [A1]`. Cualquier adopción selectiva futura requiere ADR explícito en `npf-doc-technical-design`. | Respetar `NPF [A1]` (autonomía autocontenida del core de la factory). |

### 4.2 Criterios verificables de retiro definitivo de `p12nt-lib-*` (`[D2]`)

Un repositorio legado `p12nt-lib-*` (`p12nt-lib-observability`, `p12nt-lib-fastapi-kit`, `p12nt-lib-web-client`, `p12nt-lib-persistence`, `p12nt-lib-settings`) solo puede archivarse/retirarse cuando se verifiquen simultáneamente las 4 condiciones siguientes:

1. **Cero referencias activas**: `git grep` sobre `pyproject.toml`, `uv.lock` y `src/`/`app/` de todos los repositorios activos de `P12NT` (en `main` y `develop`) devuelve `0` referencias al paquete `p12nt-lib-<nombre>`.
2. **Paridad verificada en producción**: los servicios migrados ejecutan con las versiones etiquetadas `npc-lib-*` (`vX.Y.Z`) pasando `pytest`, `pre-commit` y smoke tests de `/health`, `/ready` y `/version`.
3. **Trazabilidad documental**: se registra la fecha y última versión compatible en el historial de migración y se archiva el repositorio legado en GitHub en modo *read-only* antes de eliminarlo del workspace local.
4. **Sin regresión en Fase 2**: `p12nt-lib-messaging` y `p12nt-lib-model-client` permanecen activos en `P12NT` hasta que se cumplan las condiciones de entrada de Fase 2 definidas en [`doc/README.md`](../README.md#fase-2-diferida).

---

## 5. Estándar de Versionado CI y Exclusión de Plantillas (`[A7]`, `[Q5]`)

- **Sin `python-semantic-release` ni commits bot en `main`**: las 4 librerías operan con `.github/workflows/semver.yml` (matriz `Python 3.12` + `3.14`, `uv lock --check`, `uv sync --all-extras --locked`, `pytest`, `uv build` y job `tag-release` idempotente en `push` a `main`), alineado con `npf-release-promote` y `.agents/rules/code-quality-gates.md`.
- **Sin plantillas Copier (`[A7]`)**: `npc-template-lib` y `npc-template-svc` están formalmente descartadas; no se documentan ni versionan como parte del catálogo Fase 1.
