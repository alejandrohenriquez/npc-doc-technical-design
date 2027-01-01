# Catálogo de Librerías `npc-lib-*` y Guía de Migración

> **Proyecto**: NP Common (`NPC`)
> **Historia / Change**: `NPC-6` / `NPC-6.1` · actualizado en `NPC-9` / `NPC-9.3` (`update-migration-guide-and-aead-adr`)
> **Constitución vigente**: [`npc-doc-constitution/CONSTITUTION.md`](../../../npc-doc-constitution/CONSTITUTION.md) (`v2.0.0`)
> **Cuenta GitHub canónica**: `https://github.com/alejandrohenriquez/npc-*`
> **Alcance**: Catálogo de las **8 librerías Python compartidas (`npc-lib-*`)** publicadas en `main` (Fase 1 + Fase 2), guía de migración desde `p12nt-lib-*` (incluida la absorción de `p12nt-lib-settings` y la deprecación de `npc-lib-output-kit[fastmcp]`) y criterios verificables de retiro gradual. Las plantillas Copier (`npc-template-*`) están formalmente retiradas (`[A7]`).

---

## 1. Catálogo Publicado (`main` — 8 librerías)

Todas las librerías cumplen `requires-python = ">=3.12"` (`[A3]`), `__all__` explícito + `py.typed` (`[D2]`), cero lectura implícita de `.env` (`[S1]`), cero acoplamiento a consumidores (`[D1]`), `uv_build`, `uv.lock` determinista (`uv-audit` 0 CVEs) y CI idempotente `.github/workflows/semver.yml` sin `python-semantic-release` (`[A7]`, `[Q5]`).

| Repositorio | Paquete Python | Fase / Historia | Versión publicada | Commit `main` | Extras opcionales / Notas |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`npc-lib-observability`** | `npc_lib_observability` | Fase 1 · `NPC-2` / `NPC-9.1` | **`0.3.0`** (`v0.3.0`) | `aedd9da` | Incluye `trace_context_scope` para workers/daemons/CLIs (`OBS-5`). |
| **`npc-lib-output-kit`** | `npc_lib_output_kit` | Fase 2 · `NPC-7` / `NPC-8.2` | **`0.2.0`** (`v0.2.0`) | `4f87b36` | Core `pydantic`-only; extra `[fastmcp]` deprecado (`DeprecationWarning`). |
| **`npc-lib-fastapi-kit`** | `npc_lib_fastapi_kit` | Fase 1 · `NPC-3` / `NPC-7.2` | **`2.1.0`** (`v2.1.0`) | `67b87cb` | Re-exporta los 8 contratos canónicos de `npc-lib-output-kit`; `npc-lib-observability` opcional. |
| **`npc-lib-fastmcp-kit`** | `npc_lib_fastmcp_kit` | Fase 2 · `NPC-8.1` | **`0.1.0`** (`v0.1.0`) | `5f1bbf1` | Re-exporta los 17 símbolos core de `npc-lib-output-kit`; `npc-lib-observability` opcional. |
| **`npc-lib-web-client`** | `npc_lib_web_client` | Fase 1 · `NPC-4` / `NPC-9.2` | **`0.7.0`** (`v0.7.0`) | `ef7fc3d` | Incluye `validate_outbound_url` anti-SSRF (stdlib puro, `[S6]`) y `npc_lib_web_client.testing`. |
| **`npc-lib-persistence`** | `npc_lib_persistence` | Fase 1 · `NPC-5` | **`0.3.2`** (`v0.3.2`) | `409c081` | Extra opcional `[sqlmodel]` (`sqlmodel` + `pydantic`). |
| **`npc-lib-messaging`** | `npc_lib_messaging` | Fase 2 (`DONE`) | **`0.1.1`** (`v0.1.1`) | `b58fd44` | AMQP (`aio-pika`), Outbox Relay y despacho idempotente. |
| **`npc-lib-model-client`** | `npc_lib_model_client` | Fase 2 (`DONE`) | **`0.2.1`** (`v0.2.1`) | `214ce5c` | Cliente LLM multi-proveedor con catálogo YAML y `FakeModelClient`. |

> **Disciplina de versionado (`[Q5]`)**: Las librerías pre-`1.0.0` aplican `0.MINOR.PATCH`; `npc-lib-fastapi-kit`, que partió desde `1.0.0`, incrementó `MAJOR` a `2.0.0` por el renombrado *breaking* de paquete (`p12nt_lib_fastapi_kit` → `npc_lib_fastapi_kit`). Para cifrado AEAD (`MultiFernet`) en reposo, ver [`ADR_001_AEAD_SECRET_ENCRYPTION.md`](./ADR_001_AEAD_SECRET_ENCRYPTION.md) (diferido hasta confirmar un tercer proyecto consumidor).

---

## 2. Instalación Determinista con `uv` (Tags Inmutables sobre SSH)

Los proyectos consumidores instalan las librerías fijando tags SemVer inmutables `vX.Y.Z` (nunca `branch = "main"` en producción, `[S7]`):

```toml
[project]
requires-python = ">=3.12"
dependencies = [
    "npc-lib-observability",
    "npc-lib-output-kit",
    "npc-lib-fastapi-kit",
    # "npc-lib-fastmcp-kit",  # para servidores FastMCP
    "npc-lib-web-client",
    # Usar "npc-lib-persistence" para SQLAlchemy 2.x Async puro,
    # o "npc-lib-persistence[sqlmodel]" si el servicio usa SQLModel.
    "npc-lib-persistence[sqlmodel]",
    # Fase 2 (opt-in según arquitectura del servicio):
    # "npc-lib-messaging",
    # "npc-lib-model-client",
]

[tool.uv.sources]
npc-lib-observability = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-observability.git", tag = "v0.3.0" }
npc-lib-output-kit = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-output-kit.git", tag = "v0.2.0" }
npc-lib-fastapi-kit = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-fastapi-kit.git", tag = "v2.1.0" }
npc-lib-fastmcp-kit = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-fastmcp-kit.git", tag = "v0.1.0" }
npc-lib-web-client = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-web-client.git", tag = "v0.7.0" }
npc-lib-persistence = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-persistence.git", tag = "v0.3.2" }
npc-lib-messaging = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-messaging.git", tag = "v0.1.1" }
npc-lib-model-client = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-model-client.git", tag = "v0.2.1" }
```

> **Importante**: Todo consumidor de `npc-lib-fastapi-kit>=2.1.0` o `npc-lib-fastmcp-kit>=0.1.0` **debe declarar también `npc-lib-output-kit`** en `[tool.uv.sources]` para que `uv` resuelva la fuente Git privada de la dependencia transitiva.
> **CI con repositorios privados**: usar `actions/create-github-app-token@v2` (`vars.NPC_LIBS_APP_ID`, `secrets.NPC_LIBS_APP_PRIVATE_KEY`, `owner: alejandrohenriquez`) + `git config --global url....insteadOf` (ver [`../../llms.txt`](../../llms.txt)).

---

## 3. Guía de Migración y Adopción (`npc-lib-*`)

### 3.1 `p12nt-lib-observability` → `npc-lib-observability` (`v0.3.0`)

- **Cambio de paquete**: `p12nt_lib_observability` → `npc_lib_observability`.
- **Capacidades clave**:
  - `TraceContext` y `parse_traceparent` exponen `trace_id` y `span_id` en `TraceContextFilter` además de `traceparent`.
  - Redacción defensiva de secretos/PII en logs (`[S1]`, `[S6]`): `sanitize_text`, `SanitizingLogFilter`, `install_log_redaction`.
  - Sanitización de atributos `extra`: `BASE_ALLOWED_LOG_FIELDS`, `build_safe_log_extra`, `safe_log_extra`.
  - **Nuevo en `v0.3.0` (`OBS-5`)**: `trace_context_scope(traceparent=None)` para correlacionar ejecuciones fuera de ASGI (workers, daemons, CLIs).

```python
import sys
from npc_lib_observability import (
    configure_logging,
    install_log_redaction,
    trace_context_scope,
)

configure_logging(level="INFO", stream=sys.stderr, extra_namespaces=("my_worker",))
install_log_redaction(("httpx", "httpcore"))

with trace_context_scope() as active_traceparent:
    run_job(active_traceparent)
```

---

### 3.2 `p12nt-lib-fastapi-kit` + `p12nt-lib-settings` → `npc-lib-fastapi-kit` (`v2.1.0` en `main` · `v2.2.0` `MINOR` listo en `develop`)

- **Cambio de paquete y absorción (`[A3]`)**:
  - `p12nt_lib_fastapi_kit` → `npc_lib_fastapi_kit`.
  - `p12nt-lib-settings` se **elimina**; su funcionalidad queda absorbida por `BaseServiceSettings`, `service_settings_config`, `Environment`, `LogLevel` y validadores (`parse_cors_origins`, `validate_http_url`, `validate_positive_finite_float`).
- **Cambios *breaking* y contratos (`npc-lib-output-kit`)**:
  - **Sin prefijo hardcodeado ni lectura implícita de `.env` (`[D1]`, `[S1]`)**: declarar `model_config = service_settings_config(env_prefix="MI_PREFIJO_")`.
  - **Re-export desde `npc-lib-output-kit` (`v2.1.0`)**: los 8 contratos canónicos (`DomainError`, `ErrorCategory`, `ErrorResponse`, `HealthResponse`, `Page`, `PagedResponse`, `PaginationMeta`, `VersionResponse`) y la sanitización `422` (`sanitize_validation_errors`) provienen del núcleo `pydantic`-only de `npc-lib-output-kit`.
  - **CORS y borde (`[S2]`, `[S6]`)**: `cors_origins=None` por defecto; parámetro de límite de payload `max_request_body_bytes` (`BodySizeLimitMiddleware`).
- **Delta `v2.1.0` → `v2.2.0` (`MINOR`, pendiente `release/v2.2.0`)**: ver referencia completa, firmas 1:1 y matriz de adopción en [`EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`](./EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md).

| Versión | Estado Gitflow | Incremento SemVer | Superficie agregada / Extra opcional |
| :--- | :--- | :---: | :--- |
| **`v2.1.0`** | Publicada en `main` | Base | `19` símbolos base (`create_app`, `BaseServiceSettings`, contratos re-exportados, validadores). |
| **`v2.2.0`** | Integrada en `develop` (pendiente `release/v2.2.0`) | **`MINOR`** | **`42` símbolos totales**: +`15` primitivas de borde (`RateLimit*`, `trusted_proxies`, CSRF `Origin`/`Referer`, `CookiePolicy`/cookies `HttpOnly`, `validate_production_secret`, `validate_auth_enabled_in_production`) y +`8` de autenticación/auditoría Zero-PII (`Argon2idPasswordVerifier` bajo extra opcional **`[auth]`** con `argon2-cffi>=23.1.0`, `InMemoryRevokedTokenStore`, `normalize_login_identifier`, `validate_argon2id_hash_format`, `build_auth_audit_event`). |

```python
from npc_lib_fastapi_kit import (
    BaseServiceSettings,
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

### 3.3 `p12nt-lib-web-client` → `npc-lib-web-client` (`v0.7.0`)

- **Cambio de paquete**: `p12nt_lib_web_client` → `npc_lib_web_client`.
- **Cambios *breaking* y mejoras clave**:
  - **`env_prefix` explícito (`[D1]`, `[S1]`)** e inyección de `env={...}` sin mutar `os.environ`.
  - **`OPENAPI_URL` opcional por defecto** (`require_openapi_url=False`), soporte `headers` por llamada, `204 No Content` y `PagedResponseStrategy` compatible con `data`+`meta` además de `items`.
  - **Testing sin sockets**: `npc_lib_web_client.testing` (`FakeHttpTransport`, `RecordedRequest`) y captura acotada `max_error_body_bytes=65_536`.
  - **Nuevo en `v0.7.0` (`[S6]`)**: validador anti-SSRF puro `validate_outbound_url` para URLs salientes configurables (webhooks, probes), sin fugas de URL cruda en mensajes de `ValueError`.

```python
from npc_lib_web_client import create_web_client, load_config, validate_outbound_url

config = load_config("web_client.yaml", env_prefix="P12NT_")
client = create_web_client(config)

# Para webhooks/probes configurables (combinar con allow_redirects=False y controles de egress):
safe_hook_url = validate_outbound_url(
    "https://api.example.com/webhooks/notify",
    allowed_hosts=("api.example.com",),
    allowed_ports=(443,),
    allow_query=False,
)
```

---

### 3.4 `p12nt-lib-persistence` → `npc-lib-persistence` (`v0.3.2`)

- **Cambio de paquete**: `p12nt_lib_persistence` → `npc_lib_persistence`.
- **Cambios *breaking* y mejoras clave**:
  - **Extra opcional `[sqlmodel]` (`[A3]`)**: el núcleo soporta SQLAlchemy 2.x Async puro (`SQLAlchemyTimestampMixin`); los servicios SQLModel declaran `npc-lib-persistence[sqlmodel]` (`TimestampMixin`).
  - **Resiliencia y utilidades (`[A6]`)**: `transaction()`, `read_only`, `ready(timeout=...)`, `is_unique_violation`, `ensure_utc`, `to_naive_utc`, `generate_id` y `async_init_db` fuera de banda (nunca DDL en `lifespan_database`, `[S3]`).

```python
from npc_lib_persistence import (
    Database,
    SQLAlchemyTimestampMixin,
    ensure_utc,
    is_unique_violation,
)
```

---

### 3.5 `npc-lib-output-kit` (`v0.2.0`) y `npc-lib-fastmcp-kit` (`v0.1.0`)

- **Deprecación de `npc-lib-output-kit[fastmcp]`**: el submódulo `npc_lib_output_kit.fastmcp` emite `DeprecationWarning` desde `v0.2.0` y se mantiene solo por retrocompatibilidad temporal (`[D2]`).
- **Migración / adopción *greenfield* FastMCP**: usar `npc-lib-fastmcp-kit` (`v0.1.0`), que re-exporta los 17 símbolos core de `npc-lib-output-kit` y añade factory `create_mcp_server`, `run_mcp_server`, `BaseMcpSettings` (`env_file=None`, `hide_input_in_errors=True`), rutas `/health`/`/ready`/`/version`, logging estricto a `sys.stderr`, `McpTraceContextMiddleware` y `McpErrorHandlingMiddleware`.

```python
from npc_lib_fastmcp_kit import (
    BaseMcpSettings,
    create_mcp_server,
    mcp_settings_config,
    run_mcp_server,
)

class McpSettings(BaseMcpSettings):
    model_config = mcp_settings_config(env_prefix="MYMCP_")

mcp = create_mcp_server("my-mcp-server", version="0.1.0")
run_mcp_server(mcp, transport="stdio")
```

---

### 3.6 Fase 2 Publicada: `npc-lib-messaging` (`v0.1.1`) y `npc-lib-model-client` (`v0.2.1`)

- **`npc-lib-messaging` (`v0.1.1`)**: parametrizar `exchange_name` y `attempt_header` según la topología del proyecto consumidor; las tablas SQL del Outbox residen en el servicio consumidor.
  ```python
  from npc_lib_messaging import build_service_topology

  topology = build_service_topology(
      "orders-svc",
      ("orders.created",),
      exchange_name="myapp.domain.events",
  )
  ```
- **`npc-lib-model-client` (`v0.2.1`)**: pasar `env={...}` en lugar de mutar `os.environ` y usar `npc_lib_model_client.testing.FakeModelClient` en pruebas unitarias sin red.
  ```python
  from npc_lib_model_client import load_model_config, open_model_client

  catalog = load_model_config("models.yaml", env=runtime_env)
  async with open_model_client(catalog) as llm:
      ...
  ```

---

## 4. Plan de Adopción por Ecosistema y Retiro Gradual de `p12nt-lib-*`

### 4.1 Estrategia por proyecto consumidor

| Proyecto | Estrategia recomendada | Restricciones constitucionales |
| :--- | :--- | :--- |
| **`P12NT` (`proyecto-12nt`)** | Migración por olas: (1) servicios piloto (`svc-gov-*` / `bff-*`) reemplazando `p12nt-lib-*` y eliminando `p12nt-lib-settings`; (2) resto de servicios `svc`/`bff`/`api-gateway` y adopción de `npc-lib-messaging` / `npc-lib-model-client` según corresponda; (3) validar `uv lock --check` y `pytest >=90%` en cada repo. | Mantener `env_prefix="P12NT_"` explícito; usar `npc-lib-persistence[sqlmodel]` en servicios SQLModel; migrar en ramas `feature/*` (`[Q6]`). |
| **`OPENDATA` (`opendata`)** | Adopción directa *greenfield* en servicios Python `>=3.12` (`opendata-bff-monitor`, `opendata-svc-chilecompra-ingestor`) con `env_prefix="OPENDATA_"` y `npc-lib-persistence` sin extra `[sqlmodel]`. | Cero lectura implícita de `.env` (`[S1]`); compatibilidad con `Python >=3.12` (`[A3]`). |
| **`NPF` (`np-factory`)** | **Sin adopción obligatoria**: `npf-*` permanece 100% autocontenido por `NPF [A1]`. Cualquier adopción selectiva futura requiere ADR explícito en `npf-doc-technical-design`. | Respetar `NPF [A1]` (autonomía autocontenida del core de la factory). |

### 4.2 Criterios verificables de retiro definitivo de `p12nt-lib-*` (`[D2]`)

Un repositorio legado `p12nt-lib-*` (`p12nt-lib-observability`, `p12nt-lib-fastapi-kit`, `p12nt-lib-web-client`, `p12nt-lib-persistence`, `p12nt-lib-settings`, `p12nt-lib-messaging`, `p12nt-lib-model-client`) solo puede archivarse/retirarse cuando se verifiquen simultáneamente las 4 condiciones siguientes:

1. **Cero referencias activas**: `git grep` sobre `pyproject.toml`, `uv.lock` y `src/`/`app/` de todos los repositorios activos de `P12NT` (en `main` y `develop`) devuelve `0` referencias al paquete `p12nt-lib-<nombre>`.
2. **Paridad verificada en producción**: los servicios migrados ejecutan con las versiones etiquetadas `npc-lib-*` (`vX.Y.Z`) pasando `pytest`, `pre-commit` y smoke tests de `/health`, `/ready` y `/version`.
3. **Trazabilidad documental**: se registra la fecha y última versión compatible en el historial de migración y se archiva el repositorio legado en GitHub en modo *read-only* antes de eliminarlo del workspace local.
4. **Cobertura Fase 2 verificada**: `npc-lib-messaging` (`v0.1.1`) y `npc-lib-model-client` (`v0.2.1`) ya están publicadas (ver [`doc/README.md`](../README.md#fase-2-publicada)); sus contrapartes `p12nt-lib-*` solo se retiran al cumplir los criterios 1–3.

---

## 5. Estándar de Versionado CI y Exclusión de Plantillas (`[A7]`, `[Q5]`)

- **Sin `python-semantic-release` ni commits bot en `main`**: las 8 librerías operan con `.github/workflows/semver.yml` (matriz `Python 3.12` + `3.14`, `uv lock --check`, `uv sync --all-extras --locked`, `pytest`, `uv build` y job `tag-release` idempotente en `push` a `main`), alineado con `npf-release-promote` y `.agents/rules/code-quality-gates.md`.
- **Sin plantillas Copier (`[A7]`)**: `npc-template-lib` y `npc-template-svc` están formalmente descartadas; no se documentan ni versionan como parte del catálogo.
