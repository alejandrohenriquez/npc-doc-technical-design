# Especificación de Alcance (Scope) — Librerías `npc-lib-*`

> **Proyecto**: NP Common (`NPC`)
> **Versión documental**: `0.6.0` (`2026-12-30`, SemVer 2.0.0 — `[Q5]`)
> **Constitución vigente**: [`npc-doc-constitution/CONSTITUTION.md`](../../../npc-doc-constitution/CONSTITUTION.md) (`v2.0.0`)
> **Ámbito**: Definición normativa del alcance incluido (*In-Scope*), exclusiones explícitas (*Out-of-Scope*), superficie contractual (`__all__`), arquitectura interna y decisiones `P0`+`P1` para las **8 librerías compartidas (`npc-lib-*`)** (Fase 1 + Fase 2) en el workspace `np-common`. Las plantillas Copier (`npc-template-*`) fueron descartadas formalmente (`CONSTITUTION.md v2.0.0`, `[A7]`).

---

## 1. Propósito y Contexto

El workspace `np-common` concentra las librerías técnicas Python reutilizables y transversales para todos los proyectos gestionados por NP Factory (`P12NT`, `OPENDATA`, `NPF` y futuros proyectos consumidores). Este documento fija los límites de responsabilidad de cada repositorio `npc-lib-*`, evitando:

- Acoplamiento de dominio, prefijos o convenciones de un proyecto consumidor (`[D1]`).
- Proliferación de librerías triviales (<100 LOC) o abstracciones especulativas (`[A3]`, `[A5]`).
- Mantenimiento de plantillas Copier (`npc-template-*`) innecesarias (`[A7]`).
- Fugas de configuración implícita (`.env`), secretos o datos personales (PII) en librerías transversales (`[S1]`, `[S6]`).

> **Estado de ejecución**: Las 4 librerías `npc-lib-*` completaron su migración agnóstica (`p12nt-` → `npc-`), las mejoras Ola 1 (`P0`) + Ola 2 (`P1`) derivadas del contraste cross-proyecto ([`LIBS_CROSS_PROJECT_OPPORTUNITIES.md`](./LIBS_CROSS_PROJECT_OPPORTUNITIES.md)), el retiro de `python-semantic-release` a favor de `.github/workflows/semver.yml` idempotente y su promoción a `main` (`NPC-2`..`NPC-5` en `DONE`; ver catálogo de versiones y guía de migración en [`PHASE1_MIGRATION_GUIDE.md`](./PHASE1_MIGRATION_GUIDE.md)). Decisiones arquitectónicas ratificadas: (1) `cors_origins=None` por defecto en `create_app` con validación fail-fast ante `allow_credentials=True` y `"*"`; (2) `<PREFIX><SERVICE>_OPENAPI_URL` opcional por defecto en `npc-lib-web-client`; (3) `sqlmodel` como extra opcional `npc-lib-persistence[sqlmodel]` con soporte nativo para SQLAlchemy 2.x Async puro; y (4) descarte definitivo de `npc-template-lib` y `npc-template-svc` (`[A7]`).

---

## 2. Catálogo y Grafo de Dependencias (Fase 1 y Fase 2)

| Repositorio | Fase | Capa (`[A2]`) | Historia | Versión publicada (`main`) | Paquete Objetivo | Dependencias Internas `NPC` |
| :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| **`npc-lib-observability`** | Fase 1 | `lib` | `NPC-2` / `NPC-9` (`DONE`) | **`0.3.0`** (`v0.3.0`) | `npc_lib_observability` | Ninguna |
| **`npc-lib-output-kit`** | Fase 2 | `lib` | `NPC-7` (`DONE`) | **`0.2.0`** (`v0.2.0`) | `npc_lib_output_kit` | Ninguna (extra `[fastmcp]` deprecado) |
| **`npc-lib-fastapi-kit`** | Fase 1 | `lib` | `NPC-3` (`DONE`) | **`2.1.0`** (`v2.1.0`) | `npc_lib_fastapi_kit` | Base: `npc-lib-output-kit` (sin `[fastmcp]`); opcional en runtime: `npc-lib-observability` |
| **`npc-lib-fastmcp-kit`** | Fase 2 | `lib` | `NPC-8` (`DONE`) | **`0.1.0`** (`v0.1.0`) | `npc_lib_fastmcp_kit` | Base: `npc-lib-output-kit` (sin `[fastmcp]`); opcional en runtime: `npc-lib-observability` |
| **`npc-lib-web-client`** | Fase 1 | `lib` | `NPC-4` / `NPC-9` (`DONE`) | **`0.7.0`** (`v0.7.0`) | `npc_lib_web_client` | Ninguna (hook `header_provider` desacoplado de `observability`) |
| **`npc-lib-persistence`** | Fase 1 | `lib` | `NPC-5` (`DONE`) | **`0.3.2`** (`v0.3.2`) | `npc_lib_persistence` | Ninguna (extra opcional `[sqlmodel]`) |
| **`npc-lib-messaging`** | Fase 2 | `lib` | Fase 2 (`DONE`) | **`0.1.1`** (`v0.1.1`) | `npc_lib_messaging` | Ninguna (`exchange_name` y `attempt_header` parametrizables) |
| **`npc-lib-model-client`** | Fase 2 | `lib` | Fase 2 (`DONE`) | **`0.2.1`** (`v0.2.1`) | `npc_lib_model_client` | Ninguna (catálogo YAML con `env` inyectable) |

```mermaid
flowchart TD
    subgraph Libs["Librerias Compartidas Agnosticas (npc-lib-*)"]
        Obs["npc-lib-observability (v0.3.0)"]
        OutputKit["npc-lib-output-kit (v0.2.0)
core pydantic"]
        FastAPI["npc-lib-fastapi-kit (v2.1.0)
+ BaseServiceSettings parametrizable"]
        FastMCP["npc-lib-fastmcp-kit (v0.1.0)
+ BaseMcpSettings parametrizable"]
        WebClient["npc-lib-web-client (v0.7.0)"]
        Persistence["npc-lib-persistence (v0.3.2)
+ extra opcional sqlmodel"]
        Messaging["npc-lib-messaging (v0.1.1)
AMQP + Outbox Relay"]
        ModelClient["npc-lib-model-client (v0.2.1)
Multi-provider LLM"]
    end

    subgraph Consumers["Proyectos Consumidores (P12NT, OPENDATA, NPF, ...)"]
        SvcApp["Microservicios / BFFs / Workers / MCP"]
    end

    FastAPI --> OutputKit
    FastMCP --> OutputKit
    FastMCP -. "integracion opcional" .-> Obs
    FastAPI -. "integracion opcional" .-> Obs
    WebClient -. "header_provider desacoplado" .-> Obs

    SvcApp --> Obs
    SvcApp --> OutputKit
    SvcApp --> FastAPI
    SvcApp --> FastMCP
    SvcApp --> WebClient
    SvcApp --> Persistence
    SvcApp --> Messaging
    SvcApp --> ModelClient
```

### Orden de Publicación Sugerido (sin bloqueo de templates)

1. **`NPC-2` (`npc-lib-observability`)**, **`NPC-4` (`npc-lib-web-client`)** y **`NPC-5` (`npc-lib-persistence`)**: ejecutables e integrables en paralelo sin dependencias previas.
2. **`NPC-3` (`npc-lib-fastapi-kit`)**: depende únicamente de `NPC-2` (integración opcional con `npc_lib_observability`).
3. **`NPC-6` (`npc-doc-technical-design`)**: publicación del catálogo de versiones `vX.Y.Z` y guía de migración gradual desde `p12nt-lib-*`.

---

## 3. Invariantes Transversales de Alcance (`npc-lib-*`)

- **Agnosticismo total (`[D1]`)**: cero referencias a proyectos consumidores (`P12NT_`, `OPENDATA_`, `NPF_`, `proyecto-12n`), reglas de negocio, tablas de dominio o DTOs específicos de negocio. Toda convención de entorno se parametriza mediante argumentos explícitos o `env_prefix`.
- **Frontera pública explícita (`[D2]`)**: paquete raíz `src/npc_lib_<nombre>/__init__.py` con `__all__` explícito y archivo marcador `py.typed` (PEP 561). Los consumidores importan exclusivamente desde la raíz del paquete.
- **Compatibilidad y empaquetado (`[A3]`, `[Q3]`, `[S7]`)**: `requires-python = ">=3.12"`, build backend `uv_build`, `uv.lock` determinista verificado con `uv lock --check`, pruebas automatizadas con cobertura mínima **`pytest` ≥90%**, y verificación de empaquetado con `uv build`.
- **Sin runtime propio ni lectura implícita de `.env` (`[A2]`, `[S1]`)**: las librerías no incluyen `Dockerfile`, servidores embebidos ni descubrimiento automático de archivos `.env`; los secretos y URLs entran siempre desde el entorno de proceso o inyección explícita del consumidor.
- **Arquitectura Limpia y SOLID pragmático (`[A1]`, `[A5]`, `[A3]`)**: dirección de dependencias hacia adentro (`infrastructure` → `application` → `domain`), puertos estrechos con `typing.Protocol` únicamente en fronteras reales (sin interfaces pasamano especulativas), y herencia explícita de protocolos en implementaciones productivas.
- **Distribución y ciclo de vida (`[Q5]`, `[Q6]`, `[A7]`)**: cuenta GitHub canónica `github.com/alejandrohenriquez/npc-lib-*`, distribución por tags SemVer 2.0.0 inmutables (`vX.Y.Z`) sobre Gitflow (`main`/`develop`, `release/vX.Y.Z`, `hotfix/vX.Y.Z`), **sin `python-semantic-release`** ni plantillas Copier.

---

## 4. Especificación de Alcance — Librerías Compartidas (`npc-lib-*`)

---

### 4.1 `npc-lib-observability`

- **Historia**: `NPC-2` · **Capa**: `lib` (`[A2]`)
- **Paquete Python objetivo**: `npc_lib_observability` (repositorio `github.com/alejandrohenriquez/npc-lib-observability`)
- **Origen semilla en disco**: `p12nt-lib-observability` (`v0.1.0`)
- **Dependencias runtime permitidas**: `python-json-logger` + biblioteca estándar de Python (`logging`, `contextvars`, `re`, `secrets`, `typing`). Sin dependencias de FastAPI, Starlette, Pydantic ni SDKs de telemetría pesados (`[A3]`).

#### Propósito

Estandarizar la observabilidad mínima (`[S4]`, `[S6]`) en aplicaciones Python ASGI, workers y CLIs mediante dos capacidades ortogonales y livianas: **gestión/propagación de contexto de traza W3C `traceparent`** y **configuración centralizada de logging estructurado JSON** bajo política Zero-PII.

#### Alcance Incluido (*In-Scope*)

1. **Gestión de contexto W3C `traceparent` (capa `domain`)**:
   - Generación criptográficamente segura (`secrets.token_hex`) de cabeceras W3C `traceparent` conformes a la versión `00` (`00-<32-hex-trace-id>-<16-hex-span-id>-01`).
   - Validación estricta del formato W3C rechazando `trace_id` todo ceros (`0`×32) y `span_id` todo ceros (`0`×16), con retorno `TypeGuard[str]` para estrechamiento estático de tipos.
   - Gestión de estado asíncrono seguro por solicitud/tarea mediante `ContextVar[str]` (`traceparent_ctx`).
   - Utilidad `get_traceparent_header()` para propagar el contexto activo hacia llamadas salientes (ej. `header_provider` de `npc-lib-web-client` o clientes `httpx`/`aiohttp`).
2. **Middleware ASGI agnóstico de framework (capa `infrastructure/asgi`)**:
   - Puerto de entrada estrecho `ASGIApp` (`typing.Protocol` en `domain/ports/asgi_app.py`) e implementación concreta `TraceContextMiddleware(ASGIApp)`.
   - Para solicitudes `scope["type"] == "http"`: extrae la cabecera entrante `traceparent`, valida o genera una nueva si falta o es inválida, asigna `traceparent_ctx` durante el ciclo de vida de la solicitud (con `reset(token)` garantizado en `finally`) e inyecta/sobrescribe la cabecera `traceparent` en la respuesta HTTP (`http.response.start`).
   - Para eventos no HTTP (p. ej. `lifespan`, `websocket`), delega sin interferir.
3. **Logging estructurado JSON acotado a namespaces y redacción de secretos (capa `infrastructure/logging`)**:
   - Función `configure_logging(level="INFO", stream=None, namespaces=None, *, extra_namespaces=None, sanitize_logs=True, extra_redaction_patterns=None)` sobre `logging` estándar + `python-json-logger`.
   - Renombrado canónico de campos estándar: `asctime` → `timestamp`, `levelname` → `level`, preservando `name`, `message` y `extra` escalares.
   - Aplicación restringida exclusivamente a namespaces declarados (por defecto: `app`, `application`, `infrastructure`, `__main__`, `npc_lib_observability`) más `extra_namespaces` aditivos con `propagate = False`, evitando reconfigurar el formato de loggers de terceros; documentando `stream=sys.stderr` para `mcp`/`wrk`/`cli`.
   - Filtro `TraceContextFilter(logging.Filter)` que adjunta automáticamente `traceparent`, `trace_id` y `span_id` (vía `parse_traceparent`) al `LogRecord`.
   - Filtro `SanitizingLogFilter(logging.Filter)` + utilidad `sanitize_text(...)` + `install_log_redaction(loggers=...)` que enmascara credenciales embebidas en URLs/DSNs (`://user:***@host`) y `Authorization: Bearer/Token ***` (extensible con patrones/secretos del consumidor e instalable en loggers de terceros como `httpx`, `httpcore`, `uvicorn.access`).
4. **Política Zero-PII por diseño (`[S1]`, `[S6]`)**:
   - Nunca inspecciona ni loguea payloads HTTP, query strings, cookies ni cabeceras de autorización.
   - Provee `BASE_ALLOWED_LOG_FIELDS`, `safe_log_extra(values, *, allowed_fields=...)` y `build_safe_log_extra(extra_fields)` como filtro *fail-closed* de campos escalares finitos.

#### Superficie de API Pública (`npc_lib_observability.__all__`)

| Símbolo | Capa | Rol |
| :--- | :--- | :--- |
| `BASE_ALLOWED_LOG_FIELDS` | `domain` | Conjunto base agnóstico de campos escalares técnicos permitidos en logs. |
| `TraceContext` | `domain` | Value object inmutable (`version`, `trace_id`, `span_id`, `flags`, `raw`) resultante de `parse_traceparent`. |
| `traceparent_ctx` | `domain` | `ContextVar[str]` con el `traceparent` activo en la corrutina actual. |
| `generate_w3c_traceparent()` | `domain` | Genera una cabecera W3C `traceparent` válida (`00-<trace>-<span>-01`). |
| `is_valid_traceparent(val)` | `domain` | Valida formato W3C y retorna `TypeGuard[str]`. |
| `parse_traceparent(val)` | `domain` | Parsea un `traceparent` W3C válido en `TraceContext` (o `None`). |
| `get_traceparent_header()` | `domain` | Retorna `{"traceparent": ...}` si hay contexto activo o `{}`. |
| `trace_context_scope(traceparent=None)` | `domain` | Context manager para enlazar y restaurar W3C `traceparent` en contextos no-ASGI (`workers`/`daemons`/`CLIs`). |
| `safe_log_extra(...)`, `build_safe_log_extra(...)` | `domain` | Filtro *fail-closed* de campos escalares para `extra` Zero-PII. |
| `sanitize_text(...)` | `domain` | Enmascara credenciales en URLs/DSNs, cabeceras `Authorization` y secretos/patrones opcionales. |
| `TraceContextMiddleware` | `infrastructure` | Middleware ASGI 3 para extracción, generación, aislamiento y eco de `traceparent`. |
| `TraceContextFilter` | `infrastructure` | `logging.Filter` que enriquece los `LogRecord` con `traceparent`, `trace_id` y `span_id`. |
| `SanitizingLogFilter` | `infrastructure` | `logging.Filter` de defensa en profundidad que redacta secretos/DSNs en mensajes y trazas. |
| `configure_logging(...)` | `infrastructure` | Configura salida JSON estructurada en namespaces propios (+ `extra_namespaces` aditivos). |
| `install_log_redaction(...)` | `infrastructure` | Adjunta idempotentemente `SanitizingLogFilter` a loggers propios o de terceros. |

#### Alcance Excluido (*Out-of-Scope*)

- SDKs pesados de telemetría distribuida (OpenTelemetry completo, exportadores OTLP, Prometheus, Sentry, Datadog) — salvo ADR futuro (`[A3]`).
- Cabeceras propietarias heredadas como `X-Correlation-ID` o `X-Request-ID` como reemplazo de W3C `traceparent`.
- Logueo automático de acceso HTTP con cuerpos, parámetros de consulta o cabeceras sensibles (`[S6]`).
- Lectura de variables de entorno o archivos `.env` para configurar el nivel de log (`[S1]`); el nivel se pasa como argumento explícito desde el *composition root* del consumidor.
- Reemplazo del módulo `logging` estándar por frameworks alternativos (`loguru`, `structlog`).

#### Brechas Detectadas en Código Semilla (`p12nt-lib-observability` → `npc-lib-observability`)

- **Renombrado e identidad**: `pyproject.toml`, `src/p12nt_lib_observability/`, tests y `README.md` referencian `p12nt-lib-observability` y `proyecto-12n`.
- **Namespace por defecto**: `configure_logging.py` declara `"p12nt_lib_observability"` en `DEFAULT_NAMESPACES`; debe actualizarse a `"npc_lib_observability"`.
- **Compatibilidad Python**: `pyproject.toml` declara `requires-python = ">=3.14"`; debe bajarse a `">=3.12"` (`[A3]`).
- **Release automation**: eliminar `python-semantic-release` de `pyproject.toml` y `.github/workflows/release.yml` (`[A7]`, `[Q5]`, `[Q6]`).
- **Punto a confirmar en OpenSpec de `NPC-2` (`[D1]`)**: el criterio de aceptación de `NPC-2` menciona emitir logs JSON con `trace_id`/`span_id`, mientras que `TraceContextFilter` en el código semilla solo inyecta `record.traceparent`. Al planificar `NPC-2`, definir explícitamente en `specs/` si `TraceContextFilter` inyectará `traceparent` más los campos derivados `trace_id` y `span_id` (extraídos del `traceparent` válido) manteniendo compatibilidad hacia atrás.

---

### 4.2 `npc-lib-fastapi-kit`

- **Historia**: `NPC-3` · **Capa**: `lib` (`[A2]`)
- **Paquete Python objetivo**: `npc_lib_fastapi_kit` (repositorio `github.com/alejandrohenriquez/npc-lib-fastapi-kit`)
- **Origen semilla en disco**: `p12nt-lib-fastapi-kit` (`v1.0.0`) + absorción de `p12nt-lib-settings` (<50 LOC, `[A3]`)
- **Dependencias runtime permitidas**: `fastapi`, `pydantic`, `pydantic-settings` y **`npc-lib-output-kit>=0.1.0`** (núcleo puro, sin `[fastmcp]`), re-exportando sin *breaking changes* (`[D2]`) los 8 contratos canónicos (`DomainError`, `ErrorCategory`, `ErrorResponse`, `HealthResponse`, `Page`, `PagedResponse`, `PaginationMeta`, `VersionResponse`) y reutilizando `sanitize_validation_errors` y `redact_secrets`. Extra opcional `[auth]`: `argon2-cffi>=23.1.0` (carga perezosa exclusivamente al instanciar `Argon2idPasswordVerifier`). Integración con `npc-lib-observability` **estrictamente opcional** (detección segura en tiempo de ejecución cuando el consumidor habilita `enable_trace_context`).
- **Versión y referencia técnica**: publicada en `main` como `v2.1.0` (`19` símbolos base); las capacidades `edge-security` (`NPC-11.1`) y `optional-auth` (`NPC-12.1`) están integradas en `develop` listas para `release/v2.2.0` (`MINOR`, `42` símbolos totales). Ver guía completa y firmas 1:1 en [`EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`](./EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md).

#### Propósito

Proveer el kit de *bootstrapping* HTTP canónico para servicios y BFFs FastAPI: factoría `create_app`, taxonomía de errores de dominio desacoplada de códigos HTTP, manejadores globales con sobre de error uniforme, esquemas estándar de salud y paginación, **configuración base parametrizable** (`env_prefix` explícito, cero `.env`), **primitivas de seguridad de borde** (*rate limiting*, CSRF `Origin`/`Referer`, cookies `HttpOnly` y guardas *fail-fast* de producción) y **extra opcional `[auth]` + auditoría Zero-PII**.

#### Alcance Incluido (*In-Scope*)

1. **Excepciones y paginación de dominio desacopladas de transporte (capa `domain/`)**:
   - Enumeración semántica `ErrorCategory(StrEnum)`: `BAD_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `CONFLICT`, `UNPROCESSABLE`, `RATE_LIMITED`, `UNAVAILABLE`.
   - Clase base `DomainError(Exception)` libre de FastAPI y de códigos HTTP crudos (`status_code`), con soporte para `code`, `category` (default `ErrorCategory.BAD_REQUEST`), `message`, `detail` y `headers: Mapping[str, str] | None = None` sobreescribibles a nivel de subclase o instancia.
   - Contenedor puro `Page[T]` (`@dataclass(frozen=True, slots=True)` solo stdlib: `items: tuple[T, ...]`, `page`, `page_size`, `total_count`, propiedad `has_next`) para repositorios y casos de uso sin importar Pydantic/FastAPI.
2. **Factoría de aplicación FastAPI y protección de borde (capa `infrastructure/fastapi`)**:
   - `create_app(...)`: configura metadatos OpenAPI (`title`, `version`, `description`, `lifespan`, `**kwargs`), registra `TraceContextMiddleware` desde `npc_lib_observability` cuando `enable_trace_context=True` y el paquete está instalado, registra `BodySizeLimitMiddleware` cuando se configura `max_request_body_bytes` (rechazo HTTP `413` con `ErrorResponse`, `[S6]`), configura `CORSMiddleware` solo cuando se suministran orígenes (`cors_origins=None` por defecto — **decisión ratificada** — con `cors_origin_regex` opcional y rechazo *fail-fast* si `"*"` se combina con `cors_allow_credentials=True` `[S2]`), registra manejadores globales de excepciones y monta rutas operacionales `/health`, `/ready` (con `readiness_check: Callable[[], Awaitable[bool]] | None` acotado por `readiness_timeout_seconds`, retornando `503` si falla) y `/version` (`VersionResponse` coherente con `[S4]`/`[Q5]`).
3. **Manejadores globales de excepciones (capa `infrastructure/fastapi`)**:
   - `register_exception_handlers(app)` y handlers individuales:
     - `domain_error_handler`: traduce `ErrorCategory` → código HTTP estándar RFC 9110 (`400`, `401`, `403`, `404`, `409`, `422`, `429`, `503`), propaga `exc.headers` y serializa `ErrorResponse`.
     - `validation_error_handler`: traduce `RequestValidationError` → HTTP `422` (`code="VALIDATION_ERROR"`) proyectando únicamente `{loc, msg, type}` (excluyendo siempre `input` crudo y objetos `ctx` no serializables, enmascarando campos sensibles `[S1]`/`[S6]`).
     - `http_exception_handler`: traduce `StarletteHTTPException` → HTTP `exc.status_code` (`code="HTTP_<status>"`) preservando `exc.headers`.
     - `unhandled_exception_handler`: registra el error de forma sanitizada y responde HTTP `500` (`code="INTERNAL_SERVER_ERROR"`, `detail=None`) sin filtrar trazas ni secretos (`[S2]`, `[S6]`).
4. **Esquemas canónicos de respuesta Pydantic v2 inmutables (`frozen=True`) y contratos OpenAPI**:
   - `ErrorResponse(code, message, detail=None)`, `STANDARD_ERROR_RESPONSES` y helper `error_responses(*codes)`.
   - `HealthResponse(status="ok", service=None, version=None)` y `VersionResponse(service, version, environment=None)`.
   - `PaginationMeta(total_count=None, next_page_token=None, page=None, page_size=None, has_next=False)` con factory `PaginationMeta.from_page(page, page_size, total_count)`.
   - `PagedResponse[T](data: list[T], meta: PaginationMeta | None = None)` con propiedad `.items` y factory `PagedResponse.from_page(page_obj, ...)`.
5. **Módulo base de configuración parametrizable y guardas de producción (`[A3]`, `[D1]`, `[S1]`)**:
   - Tipos literales canónicos: `Environment = Literal["development", "staging", "production"]` y `LogLevel = Literal["DEBUG", "INFO", "WARNING", "ERROR", "CRITICAL"]`.
   - Clase base `BaseServiceSettings(BaseSettings)` con `env_file=None`, `extra="ignore"`, `hide_input_in_errors=True` y helper `service_settings_config(env_prefix=...)` — **`env_prefix` explícito configurado por el consumidor** y **cero lectura implícita de `.env`**.
   - Validadores puros reutilizables: `parse_cors_origins`, `validate_http_url`, `validate_positive_finite_float`, y guardas *fail-fast* para `staging`/`production`: `validate_production_secret` (tiempo constante `hmac.compare_digest` contra `forbidden_defaults`, `min_bytes` UTF-8 sin filtrar secretos en `ValueError`) y `validate_auth_enabled_in_production`.
6. **Primitivas de seguridad de borde (`v2.2.0` `MINOR`, `NPC-11.1`, `[S2]`, `[S6]`)**:
   - *Rate limiting* por ventana deslizante: contratos `pure-stdlib` (`RateLimitPolicy`, `RateLimitDecision`, `RateLimitStorePort`), implementación acotada `InMemoryRateLimitStore` (`OrderedDict`, `asyncio.Lock()`, purga antes de evictar), `extract_client_ip` (resolución de derecha a izquierda detrás de `trusted_proxies` validados por CIDR) y `create_rate_limit_dependency` (HTTP `429` + `Retry-After`).
   - Protección CSRF `Origin`/`Referer`: `extract_request_origin` (precedencia estricta de `Origin`), `verify_csrf_origin` y `create_csrf_dependency` (omisión de métodos seguros, validación de cookie con modo `require_on_missing_cookie=True` para *login-CSRF*, rechazo de `"*"`, `fullmatch` de regex y HTTP `403` `CSRF_FORBIDDEN`).
   - Cookies `HttpOnly` simétricas: `SameSite`, `CookiePolicy` (rechaza `httponly != True`), `set_httponly_cookie` (anti-CRLF/NUL) y `clear_httponly_cookie` (atributos simétricos).
7. **Extra opcional `[auth]` y auditoría Zero-PII (`v2.2.0` `MINOR`, `NPC-12.1`, `[S1]`, `[S6]`)**:
   - Verificador perezoso `Argon2idPasswordVerifier` (`argon2-cffi>=23.1.0` solo con extra `[auth]`, `Type.ID`, ruta *dummy* de tiempo constante, métodos síncronos para invocar vía `asyncio.to_thread`).
   - Utilidades *pure-stdlib*: `normalize_login_identifier`, `validate_argon2id_hash_format`, puerto `TokenRevocationStorePort`, store acotado `InMemoryRevokedTokenStore` (expiración perezosa + `purge_expired`), y constructor Zero-PII `build_auth_audit_event` (`DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS`, `FORBIDDEN_AUDIT_FIELDS`, `redact_secrets`, UTC `"Z"`).

#### Superficie de API Pública (`npc_lib_fastapi_kit.__all__`, `42` símbolos)

| Símbolo | Capa | Rol |
| :--- | :--- | :--- |
| `DomainError`, `ErrorCategory` | `domain` | Excepción base de dominio (con `headers` opcionales) y categorías semánticas RFC 9110. |
| `Page` | `domain` | Contenedor de paginación puro (stdlib) para repositorios y casos de uso. |
| `Environment`, `LogLevel` | `domain` | Literales canónicos de entorno y nivel de log. |
| `RateLimitPolicy`, `RateLimitDecision`, `RateLimitStorePort` | `domain` | Contratos y puerto `Protocol` *pure-stdlib* para *rate limiting*. |
| `CookiePolicy`, `SameSite` | `domain` | Contrato inmutable y literales `"lax"` / `"strict"` para cookies `HttpOnly`. |
| `TokenRevocationStorePort` | `domain` | Puerto `Protocol` *pure-stdlib* para revocación asíncrona de `jti`. |
| `normalize_login_identifier`, `validate_argon2id_hash_format` | `domain` | Normalización segura de identificador de login y validación PHC `$argon2id$` sin fugas. |
| `DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS`, `FORBIDDEN_AUDIT_FIELDS`, `build_auth_audit_event` | `domain` | Constructor Zero-PII de eventos de auditoría UTC con lista blanca *fail-closed* y `redact_secrets`. |
| `create_app` | `infrastructure` | Factoría FastAPI (`cors_origins=None` default, `cors_origin_regex`, `readiness_check`, `/version`, `max_request_body_bytes`). |
| `BodySizeLimitMiddleware` | `infrastructure` | Middleware ASGI puro para límite de payload HTTP `413` (`[S6]`). |
| `ErrorResponse`, `STANDARD_ERROR_RESPONSES`, `error_responses` | `infrastructure` | Sobre de error inmutable y contratos OpenAPI reutilizables. |
| `HealthResponse`, `VersionResponse` | `infrastructure` | Esquemas inmutables de respuestas `/health`, `/ready` y `/version`. |
| `PagedResponse`, `PaginationMeta` | `infrastructure` | Envoltorio genérico de paginación y metadatos (con factories `from_page`). |
| `BaseServiceSettings`, `service_settings_config` | `infrastructure` | Configuración base Pydantic Settings (`env_file=None`, `hide_input_in_errors=True`, `env_prefix` explícito). |
| `parse_cors_origins`, `validate_http_url`, `validate_positive_finite_float` | `infrastructure` | Validadores puros reutilizables de configuración. |
| `validate_production_secret`, `validate_auth_enabled_in_production` | `infrastructure` | Guardas *fail-fast* para secretos y bandera de autenticación en `staging`/`production`. |
| `InMemoryRateLimitStore`, `extract_client_ip`, `create_rate_limit_dependency` | `infrastructure` | Store acotado en memoria, extracción IP `trusted_proxies` y dependencia HTTP `429`. |
| `extract_request_origin`, `verify_csrf_origin`, `create_csrf_dependency` | `infrastructure` | Extracción y validación CSRF `Origin`/`Referer` con dependencia HTTP `403`. |
| `set_httponly_cookie`, `clear_httponly_cookie` | `infrastructure` | Emisión y expiración simétrica de cookies `HttpOnly`. |
| `Argon2idPasswordVerifier` | `infrastructure` | Hasher/verificador Argon2id con carga perezosa (`[auth]`) y ruta *dummy* constante. |
| `InMemoryRevokedTokenStore` | `infrastructure` | Store acotado en memoria (`OrderedDict` + `asyncio.Lock`) para revocación `jti`. |

#### Alcance Excluido (*Out-of-Scope*)

- Flujos específicos de autenticación/autorización del consumidor (emisión y verificación JWT, flujos OAuth2/OIDC, políticas RBAC y modelos de usuario/sesión, `[D1]`, `[S2]`).
- Stores distribuidos para *rate limiting* o revocación de tokens (Redis, PostgreSQL u otro backend compartido por múltiples réplicas); la librería provee los puertos `RateLimitStorePort` / `TokenRevocationStorePort` e implementaciones acotadas en memoria.
- Persistencia, sesiones SQLModel, clientes HTTP salientes o colas de mensajería.
- Routers de negocio, DTOs de dominio de consumidores o lógica de paginación SQL.
- Lectura automática de archivos `.env` o secretos por defecto (`[S1]`).
- Repositorio separado para `settings` (expresamente prohibido por `[A3]`).

#### Brechas Detectadas en Código Semilla (`p12nt-lib-fastapi-kit` → `npc-lib-fastapi-kit`)

- **Renombrado e identidad**: paquete `p12nt_lib_fastapi_kit`, logger `"p12nt_lib_fastapi_kit.handlers"`, import opcional `from p12nt_lib_observability import TraceContextMiddleware` y docstrings con `P12NT`.
- **Absorción pendiente de `p12nt-lib-settings`**: el código semilla aún no incluye `pydantic-settings`, `BaseServiceSettings`, `Environment` ni `LogLevel`. Al absorberlo desde `p12nt-lib-settings`, **se deben eliminar** `env_prefix="P12NT_"` y `env_file=".env"`.
- **Compatibilidad Python y CI**: bajar `requires-python` de `">=3.14"` a `">=3.12"` (`[A3]`) y retirar `python-semantic-release` (`[Q5]`, `[Q6]`).
- **Puntos a confirmar en OpenSpec de `NPC-3` (`[D1]`)**:
  1. **Endpoint `/version` (`[S4]`, `[Q5]`)**: actualmente `create_app` expone `/health` y `/ready` (incluyendo `version` dentro de `HealthResponse`), mientras que `[S4]`/`[Q5]` mencionan exposición de versión (`/version`). Definir si `include_operational_routes=True` incorporará también `GET /version` devolviendo la versión inyectada dinámicamente.
  2. **CORS por defecto (`[S2]`)**: `create_app` actualmente tiene default `cors_origins=("*",)`. Evaluar en `NPC-3` si conviene cambiar el default a `None` (opt-in seguro) o mantener compatibilidad explícita documentando la restricción en producción.
  3. **Sanitización de `unhandled_exception_handler` (`[S6]`)**: `logger.exception("Unhandled internal exception during request: %s", exc)` podría registrar mensajes de excepción con PII accidental; evaluar logueo estructurado del tipo de error y sanitización conforme a `[S6]`.

---

### 4.3 `npc-lib-web-client`

- **Historia**: `NPC-4` · **Capa**: `lib` (`[A2]`)
- **Paquete Python objetivo**: `npc_lib_web_client` (repositorio `github.com/alejandrohenriquez/npc-lib-web-client`)
- **Origen semilla en disco**: `p12nt-lib-web-client` (`v0.4.0`)
- **Dependencias runtime permitidas**: `aiohttp`, `pydantic`, `pydantic-settings[yaml]`. Sin dependencias de FastAPI, SQLModel, `npc-lib-observability` ni modelos de consumidores (`[A3]`).

#### Propósito

Proveer un cliente HTTP asíncrono declarativo, tipado, resiliente y agnóstico de framework para integraciones servicio-a-servicio (S2S), BFFs y workers, gobernado por un catálogo `web_client.yaml` (también indexable por `npf-wrk-core-manager`), con resolución de URLs desde variables de entorno mediante `env_prefix` configurable.

#### Alcance Incluido (*In-Scope*)

1. **Catálogo declarativo YAML estricto (`infrastructure/yaml_config.py`, `domain/catalog/`)**:
   - Carga y validación estricta (rechazo de claves duplicadas vía `_UniqueKeyLoader`, campos desconocidos con `extra="forbid"`, extensiones distintas de `.yaml`/`.yml`, y prohibición explícita de `base_url` u `openapi_url` dentro del YAML).
   - Esquema compatible con el indexador de `npf-wrk-core-manager`:
     - `services.attributes`: `default_timeout_seconds` (>0, finito) y `retry` opcional por defecto.
     - `services.api.<service-kebab-case>`: `endpoints`, `timeout_seconds` opcional, `format` (`json` | `text` | `binary`, default `json`), `allow_redirects` opcional (default `False`), `error_policy` opcional y `retry` opcional.
     - `endpoints.<endpoint-name>`: `method` (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), `path` con placeholders `{param}`, `timeout_seconds` opcional (override por endpoint), `allow_redirects` opcional, `error_policy` y `retry` opcionales por endpoint.
   - Modelos de dominio inmutables Pydantic v2 (`frozen=True`, `extra="forbid"`): `Catalog`, `Service`, `Endpoint`, `HttpMethod`, `ResponseFormat`, `RetryPolicy`, `RequestContext`.
2. **Resolución segura de URLs por entorno con `env_prefix` configurable e inyección `env` (`[D1]`, `[S1]`)**:
   - `load_config(path, *, env_prefix: str = "", env: Mapping[str, str] | None = None, require_openapi_url: bool = False)` y `create_web_client(..., env_prefix="", env=None, require_openapi_url=False)`.
   - Resolución exclusiva desde el mapping `env` proporcionado o las variables de entorno del proceso (**cero lectura de `.env`**, cero necesidad de mutar `os.environ`):
     - `<ENV_PREFIX><NORMALIZED_SERVICE>_API_URL` (obligatoria)
     - `<ENV_PREFIX><NORMALIZED_SERVICE>_OPENAPI_URL` (**opcional por defecto — decisión ratificada** — validada sintácticamente cuando está presente; **nunca** descargada ni parseada en runtime).
   - Validación estricta de URLs: esquema `http`/`https`, `netloc` presente, sin credenciales embebidas, sin query string ni fragmento.
3. **Ejecución HTTP asíncrona y seguridad de enlace (`application/request_executor.py`, `infrastructure/aiohttp_transport.py`)**:
   - Gestión de sesión externa inyectada (`WebClient(session, catalog, ...)`), transporte inyectable sin `aiohttp.ClientSession` (`WebClient.from_transport(...)` / `transport=`) o administrada mediante context manager `create_web_client(catalog, ..., transport=None, max_error_body_bytes=65_536, limit=100, limit_per_host=20, connect_timeout_seconds=5.0)`.
   - Soporte de `headers: Mapping[str, str] | None = None` por llamada en `execute`, `execute_items`, `paginate` y `ServiceAdapter._call`/`_call_items` (fusionadas sobre `header_provider` con validación anti-CRLF/NUL), además de `allow_redirects=False` por defecto (`[S6]`).
   - Manejo nativo de `204 No Content` / cuerpo vacío en servicios `format: json` retornando `None` sin fallar.
   - Composición segura de `base_url` + `path` preservando prefijos de ruta (p. ej. `/api/v1`), validación exacta de `path_params` (sin faltantes ni sobrantes) con *percent-encoding* por segmento, soporte explícito de ausencia de body (`NO_BODY`) vs `null` JSON, y validación recursiva de `JsonValue`.
   - Decodificación estricta según formato del servicio (`JsonValue`, `str`, `bytes`) sin negociación automática ni acoplamiento a modelos del consumidor.
   - Preservación íntegra de cancelación asíncrona (`asyncio.CancelledError`).
4. **Resiliencia opt-in y políticas de error (`[A6]`, `domain/errors/`)**:
   - Reintentos estrictamente **deshabilitados por defecto** (`max_attempts=1`). Cuando se habilitan por catálogo, servicio o endpoint, aplican **exclusivamente a métodos idempotentes** (`GET`, `PUT`, `DELETE`) ante códigos configurables (`retry_on_statuses` por defecto `(502, 503, 504)`, opt-in `429`) o fallos de transporte/timeout, con *backoff* exponencial + *jitter* y respeto acotado de `Retry-After` (`respect_retry_after=True`, `max_retry_after_seconds=60.0`).
   - `ErrorPolicy` declarativa (mapeo de códigos HTTP → `ErrorKind`: `NOT_FOUND`, `REQUEST`, `UNAVAILABLE`, con `default`) y compatibilidad con clasificadores *callable*.
   - Excepción pública `WebClientError(kind, status_code, service, endpoint, body_snippet, *, response_body=None, response_json=None)` con `body_snippet` truncado a máximo 500 caracteres, `response_body`/`response_json` acotados por `max_error_body_bytes` (default `65_536`, `0` para desactivar), y nunca volcados en `str(WebClientError)` ni en logs.
   - Errores específicos: `ConfigurationError`, `RequestBindingError`, `PaginationError`.
5. **Ergonomía para consumidores y paginación reanudable (`client.py`, `service_adapter.py`, `application/paginator.py`)**:
   - `execute(...)` y `execute_items(...)` soportando de fábrica el sobre canónico de `npc-lib-fastapi-kit` (`{"data": [...], "meta": {...}}`), el formato legacy (`{"items": [...]}`) y arreglos planos `[...]`.
   - `ServiceAdapter` base (`_call`, `_call_items`) para traducir `WebClientError.kind` a excepciones de dominio del consumidor sin repetir bloques `try/except`.
   - Contratos de mapeo y paginación: `ResponseMapper[PayloadT, ResultT]`, `ItemMapper[RawItemT, DomainModelT]`, `PaginationStrategy`, `PagedResponseStrategy` (compatible con `data`+`meta` y `items`), `PageCheckpoint` (inmutable, serializable JSON) y `Paginator[DomainModelT]` (`AsyncIterator` reanudable).
6. **Observabilidad Zero-PII y propagación desacoplada (`[S4]`, `[S6]`)**:
   - Hook `header_provider: Callable[[], Mapping[str, str]] | None` evaluado por request (permite inyectar `get_traceparent_header` de `npc-lib-observability` sin acoplar ambas librerías).
   - Eventos estructurados en logger `"npc_lib_web_client"`: `web_client.request.completed` (`INFO`) y `web_client.request.failed` (`WARNING`) con lista blanca estricta de campos escalares (`service`, `endpoint`, `method`, `status`, `duration_ms`), sin payloads, headers ni query strings.

#### Superficie de API Pública (`npc_lib_web_client.__all__`)

| Categoría | Símbolos Exportados |
| :--- | :--- |
| **Cliente y ciclo de vida** | `WebClient`, `create_web_client`, `load_config`, `ServiceAdapter` |
| **Catálogo e inmutables** | `Catalog`, `Service`, `Endpoint`, `HttpMethod`, `ResponseFormat`, `RetryPolicy`, `RequestContext` |
| **Errores y políticas** | `ErrorKind`, `ErrorPolicy`, `WebClientError`, `ConfigurationError`, `RequestBindingError`, `PaginationError` |
| **Seguridad saliente (`[S6]`)** | `validate_outbound_url` (stdlib puro, opt-in) |
| **Mapeo y tipos** | `JsonValue`, `ResponseValue`, `ResponseMapper`, `ItemMapper` |
| **Paginación reanudable** | `Paginator`, `PageCheckpoint`, `PaginationStrategy`, `PagedResponseStrategy` |
| **Transporte y testing** | `HttpTransport`, `NO_BODY`, `TransportFailure`, `TransportResponse` (raíz); `FakeHttpTransport`, `RecordedRequest` (`npc_lib_web_client.testing`) |

#### Alcance Excluido (*Out-of-Scope*)

- Descubrimiento de archivos `.env` (`[S1]`).
- Flujos de autenticación específicos (OAuth2, refresh de tokens, mTLS por proveedor); el consumidor inyecta cabeceras cuando corresponda vía `header_provider`.
- Caché HTTP, *circuit breakers* distribuidos, *service discovery* dinámico (Consul/DNS SRV) o descarga/validación en vivo de documentos OpenAPI.
- Importación o construcción de modelos de dominio del consumidor, ni invocación automática de `ResponseMapper` desde `WebClient`.
- Resolución DNS y firewall de *egress* contra *DNS rebinding* (`[S6]`): las URLs del catálogo provienen exclusivamente de variables de entorno controladas por operación; para URLs configurables externas se provee `validate_outbound_url` (stdlib puro, opt-in), pero la resolución DNS y las reglas de red corresponden al servicio consumidor.

#### Brechas Detectadas en Código Semilla (`p12nt-lib-web-client` → `npc-lib-web-client`)

- **Prefijo hardcodeado `P12NT_` (Crítico `[D1]`)**: en `infrastructure/configuration/service_urls.py` línea 48 existe `prefix = f"P12NT_{name.upper().replace('-', '_')}_"`. Debe parametrizarse con `env_prefix` propagado desde `load_config(path, *, env_prefix=...)` y `create_web_client(..., env_prefix=...)`, eliminando cualquier literal `P12NT_`.
- **Renombrado e identidad**: paquete `p12nt_lib_web_client`, logger `"p12nt_lib_web_client"` en `request_executor.py`, `pyproject.toml`, `README.md` y specs.
- **Compatibilidad Python y CI**: bajar `requires-python` de `">=3.14"` a `">=3.12"` (`[A3]`) y retirar `python-semantic-release` (`[Q5]`, `[Q6]`).
- **Punto a confirmar en OpenSpec de `NPC-4` (`[D1]`)**:
  1. **Valor por defecto de `env_prefix`**: definir si `env_prefix` en `load_config` / `create_web_client` será obligatorio (sin default implícito) o si aceptará `env_prefix: str = ""` (leyendo `<SERVICE>_API_URL` cuando esté vacío y `<PREFIX>_<SERVICE>_API_URL` cuando se proporcione, normalizando guion bajo final).
  2. **Compatibilidad de envoltorio de listas (`items` vs `data`)**: `execute_items` y `PagedResponseStrategy` en el código semilla leen la clave `"items"`, mientras que `npc-lib-fastapi-kit.PagedResponse` serializa el arreglo bajo la clave `"data"` (exponiendo `.items` solo como propiedad Python). Documentar o acordar en `NPC-4` si `PagedResponseStrategy` / `execute_items` mantendrán soporte para `"items"` y opcionalmente `"data"`.

---

### 4.4 `npc-lib-persistence`

- **Historia**: `NPC-5` · **Capa**: `lib` (`[A2]`)
- **Paquete Python objetivo**: `npc_lib_persistence` (repositorio `github.com/alejandrohenriquez/npc-lib-persistence`)
- **Origen semilla en disco**: `p12nt-lib-persistence` (`v0.2.0`)
- **Dependencias runtime permitidas**: `sqlalchemy>=2.0`, `asyncpg`, `greenlet`. Extra opcional **`npc-lib-persistence[sqlmodel]`** (`sqlmodel`, `pydantic`) — **decisión ratificada** — permitiendo adopción directa en proyectos SQLAlchemy 2.x Async puros (`NPF`, `OPENDATA`) sin imponer `sqlmodel` como dependencia obligatoria (`[A3]`).

#### Propósito

Estandarizar la capa base de conectividad y ciclo de vida para persistencia relacional asíncrona (PostgreSQL + SQLAlchemy 2.x Async + `asyncpg`/`psycopg`, con soporte opcional de `SQLModel`), exponiendo un puerto tipado para inversión de dependencias, manejo transaccional explícito, mixins de auditoría UTC, helpers de errores/fechas, generación de identificadores deterministas y utilidad de inicialización de esquema **estrictamente fuera de banda** (nunca en el *lifespan* de runtime).

#### Alcance Incluido (*In-Scope*)

1. **Puerto de persistencia y motor asíncrono (`domain/port/database_protocol.py`, `infrastructure/database.py`)**:
   - Protocolo `DatabaseProtocol(Protocol)` tipado contra `sqlalchemy.ext.asyncio.AsyncSession` (compatible con `sqlmodel.ext.asyncio.session.AsyncSession`), definiendo `engine: AsyncEngine`, `ready(*, timeout=...) -> bool`, `dispose() -> None`, `get_session()`, `transaction()`, `__aenter__` y `__aexit__`.
   - Implementación concreta `Database(DatabaseProtocol)`:
     - Normalización de URLs PostgreSQL (`postgresql://` y `postgres://` → `postgresql+asyncpg://`), preservando explícitamente `postgresql+psycopg://` y URLs ya calificadas, y ocultando contraseñas en `repr(Database)` (`URL.render_as_string(hide_password=True)`, `[S1]`).
     - Soporte de `read_only: bool = False` (inyectando `default_transaction_read_only=on` para pools de solo lectura `[S2]`), `connect_timeout: float | None = None`, `pool_pre_ping=True`, `session_class` configurable (`SQLModelAsyncSession` si `sqlmodel` está instalado o `sqlalchemy.ext.asyncio.AsyncSession`) y forwarding de `**engine_kwargs`.
     - `get_session()` con **`rollback()` explícito ante excepciones** antes de propagar y context manager `transaction()` (`commit()` automático o `rollback()` en error, `[A6]`).
     - Verificación de salud acotada (`ready(*, timeout: float | None = 5.0)` con `asyncio.wait_for`) y cierre ordenado del pool (`dispose()`).
2. **Integración con ciclo de vida ASGI/FastAPI sin DDL (`infrastructure/database_lifespan.py`, `[S3]`)**:
   - `DatabaseLifespan` y `lifespan_database(database, app=None, *, verify_on_startup=True, fail_fast=False, startup_timeout=5.0)`.
   - En `__aenter__` verifica conectividad opcionalmente con logging sanitizado (lanzando error solo si `fail_fast=True`); en `__aexit__` libera conexiones (`dispose()`). **Garantía contractual**: jamás ejecuta `metadata.create_all()` ni sentencias DDL durante el arranque de la aplicación.
3. **Mixins de auditoría temporal UTC (`infrastructure/timestamp_mixin.py`)**:
   - `TimestampMixin`: compatible con `SQLModel` cuando el extra `[sqlmodel]` está instalado y con `DeclarativeBase` (`SQLAlchemyTimestampMixin` / soporte dual), con columnas `created_at` y `updated_at` `DateTime(timezone=True)` en UTC.
4. **Inicialización de esquema fuera de banda (`infrastructure/cli.py`, `[S3]`, `[S5]`)**:
   - `async_init_db(engine: AsyncEngine | DatabaseProtocol, metadata: MetaData | None = None, *, schema: str | None = None)` para comandos CLI dedicados o *bootstrapping* efímero (soporta `MetaData` explícito de SQLAlchemy o `SQLModel.metadata` cuando `sqlmodel` está disponible).
   - Validación estricta en frontera de identificadores de esquema PostgreSQL (`^[A-Za-z_][A-Za-z0-9_]*$`) antes de ejecutar `CREATE SCHEMA IF NOT EXISTS "<schema>"`.
5. **Utilidades de dominio e infraestructura repetidas (`domain/identifiers.py`, `domain/datetime_utils.py`, `infrastructure/errors.py`)**:
   - `generate_id(*values, max_value=MAX_INTEGER, min_value=1)` + `MAX_INTEGER` / `MAX_BIGINT`.
   - `ensure_utc(dt)` y `to_naive_utc(dt)` para normalización UTC segura con `asyncpg`.
   - `is_unique_violation(exc)` para detectar colisiones de unicidad (`sqlstate == "23505"` en `asyncpg`/`psycopg` y `UNIQUE constraint failed` en SQLite de pruebas).

#### Superficie de API Pública (`npc_lib_persistence.__all__`)

| Símbolo | Capa | Rol |
| :--- | :--- | :--- |
| `DatabaseProtocol` | `domain` | `Protocol` tipado a `sqlalchemy.ext.asyncio.AsyncSession` para inversión de dependencias. |
| `generate_id`, `MAX_INTEGER`, `MAX_BIGINT` | `domain` | Generador determinista de IDs enteros positivos acotados y límites PostgreSQL. |
| `ensure_utc`, `to_naive_utc` | `domain` | Normalización UTC *timezone-aware* y conversión *naive UTC* para `asyncpg`. |
| `Database` | `infrastructure` | Motor asíncrono, pool (`read_only`, `connect_timeout`), `get_session` con rollback, `transaction()` y `ready(timeout=...)`. |
| `lifespan_database` | `infrastructure` | Context manager ASGI/FastAPI configurable (`verify_on_startup`, `fail_fast`, sin DDL). |
| `TimestampMixin` | `infrastructure` | Mixin de columnas `created_at`/`updated_at` UTC *timezone-aware* (SQLAlchemy y opcionalmente SQLModel). |
| `async_init_db` | `infrastructure` | Utilidad asíncrona idempotente de inicialización CLI/fuera de banda con validación de esquema. |
| `is_unique_violation` | `infrastructure` | Detector agnóstico de violaciones de restricción única (`23505` / SQLite) en `IntegrityError`. |

#### Alcance Excluido (*Out-of-Scope*)

- Modelos de tablas de negocio (`table=True`), repositorios específicos de dominio o reglas 3FN concretas de un servicio (`[D1]`, `[S5]`).
- Ejecución de DDL (`create_all`, `ALTER TABLE`) dentro del *lifespan* HTTP/worker (`[S3]`).
- Motores de migraciones evolutivas reversibles (p. ej. Alembic o runner de archivos SQL versionados): cada servicio consumidor gestiona sus migraciones versionadas y rollbacks conforme a `[S3]`.
- Patrones especulativos sin demanda comprobada (`GenericRepository`, `UnitOfWork` abstracto genérico, soporte multi-BD NoSQL) (`[A3]`, `[A5]`).
- Lectura de `DATABASE_URL` o credenciales desde variables de entorno o `.env` dentro de la librería (`[S1]`); la URL siempre se pasa como argumento explícito al constructor `Database(url=...)`.
- Drivers síncronos (`psycopg2`, `create_engine`).

#### Brechas Detectadas en Código Semilla (`p12nt-lib-persistence` → `npc-lib-persistence`)

- **Incompatibilidad sintáctica con Python 3.12 (Bloqueante `[A3]`)**: en `src/p12nt_lib_persistence/infrastructure/database.py` línea 58 figura `except OSError, SQLAlchemyError:` (sintaxis PEP 758 exclusiva de Python 3.14+). Debe corregirse a `except (OSError, SQLAlchemyError):` para operar en `Python >=3.12`.
- **Renombrado e identidad**: paquete `p12nt_lib_persistence`, `pyproject.toml`, `README.md` y specs con referencias a `Proyecto 12NT` / `proyecto-12n`.
- **Compatibilidad Python y CI**: bajar `requires-python` de `">=3.14"` a `">=3.12"` (`[A3]`) y retirar `python-semantic-release` (`[Q5]`, `[Q6]`).
- **Punto a confirmar en OpenSpec de `NPC-5` (`[D1]`)**:
  1. **Identificadores de esquema con guiones**: `_SCHEMA_IDENTIFIER_RE` actual permite `^[A-Za-z_][A-Za-z0-9_]*$` (sin guiones), mientras que algunos consumidores pueden usar esquemas con guion (entrecomillados en DDL). Mantener la regex conservadora salvo requerimiento explícito validado en `NPC-5`.
  2. **Entry point CLI vs función programática**: actualmente el paquete exporta la función `async_init_db` sin `[project.scripts]`. Confirmar en `NPC-5` si `init-db` permanece como función invocable por los scripts del consumidor o si se añade un entrypoint CLI genérico que reciba URL/módulo de modelos por argumentos explícitos (sin `.env` implícito `[S1]`).

---

### 4.5 `npc-lib-messaging` (Fase 2)

- **Versión publicada**: `0.1.0` (`v0.1.0`) · **Capa**: `lib` (`[A2]`)
- **Paquete Python**: `npc_lib_messaging` (repositorio privado `github.com/alejandrohenriquez/npc-lib-messaging`)
- **Dependencias runtime**: `aio-pika>=9.5.0`, `python-json-logger>=4.1.0`. Compatible con `Python >=3.12`.
- **Propósito**: Proveer mensajería AMQP asíncrona con topología topic durable + colas de reintento y DLQ, publicación desde *Transactional Outbox* (`OutboxRelayRunner`) y despacho idempotente de eventos con logging Zero-PII (`safe_messaging_log_extra`).
- **Desacoplamiento agnóstico (`[D1]`)**:
  - `exchange_name: str = "domain.events"` por defecto en `build_service_topology`, `AioPikaEventPublisher` y `AmqpTopologyManager` (los consumidores declaran su exchange de proyecto, ej. `exchange_name="p12nt.events"`).
  - `attempt_header: str = "x-npc-attempt"` configurable en `AioPikaEventConsumer` (ej. `attempt_header="x-p12nt-attempt"` en `p12nt-svc-resources`).
- **Superficie pública principal**: `AioPikaEventConsumer`, `AioPikaEventPublisher`, `AmqpTopologyManager`, `IdempotentEventDispatcher`, `OutboxRelayRunner`, `IntegrationEventEnvelope`, `OutboxRecord`, `QueueTopology`, `build_service_topology`, `ConsumeDisposition`, `RelayBatchStats`, puertos (`EventPublisherPort`, `EventHandlerPort`, `EventDeduplicationStorePort`, `OutboxStorePort`).
- **Exclusiones**: lógica de dominio de eventos concretos, tablas SQL/migraciones de outbox y lectura implícita de `.env` (`[S1]`).

---

### 4.6 `npc-lib-model-client` (Fase 2)

- **Versión publicada**: `0.2.0` (`v0.2.0`) · **Capa**: `lib` (`[A2]`)
- **Paquete Python**: `npc_lib_model_client` (repositorio privado `github.com/alejandrohenriquez/npc-lib-model-client`)
- **Dependencias runtime**: `langchain-google-genai`, `langchain-ollama`, `langchain-openai`, `pydantic-settings[yaml]`. Compatible con `Python >=3.12`.
- **Propósito**: Estandarizar la invocación LLM multi-proveedor (Google, NVIDIA/OpenAI-compatible, Ollama) mediante catálogo YAML tipado, puerto hexagonal `ModelClient`, manejo estructurado de errores y `FakeModelClient` (`npc_lib_model_client.testing`) para pruebas sin red.
- **Desacoplamiento agnóstico (`[D1]`)**:
  - `load_model_config(path, *, env: Mapping[str, str] | None = None)` permite inyección explícita del entorno sin mutar `os.environ` ni leer `.env` implícitamente.
- **Exclusiones**: prompts de negocio, políticas de sanitización PII específicas de un dominio consumidor y gestión de cuotas/billing de proveedores.

---

### 4.7 `npc-lib-output-kit`

- **Historia**: `NPC-7` · **Capa**: `lib` (`[A2]`)
- **Paquete Python objetivo**: `npc_lib_output_kit` (repositorio privado `github.com/alejandrohenriquez/npc-lib-output-kit`)
- **Versión publicada**: `0.1.0` (`v0.1.0`)
- **Dependencias runtime**: núcleo base únicamente `pydantic>=2.14.1` (cero `fastapi`, cero `fastmcp`). Extra opcional: `npc-lib-output-kit[fastmcp]` (`fastmcp>=4.2.0`). Compatible con `Python >=3.12`.
- **Propósito**: Fuente única de verdad para contratos canónicos de salida, redacción de secretos, parsers tolerantes de envelopes y renderers Markdown seguros para servicios FastAPI (`svc`/`bff`), servidores FastMCP (`mcp`), CLIs y workers (`[A3]`, `[A5]`, `[D1]`, `[D2]`, `[S1]`).
- **Superficie de API pública**:
  - Núcleo (`npc_lib_output_kit.__all__`, 17 símbolos): `DomainError`, `ErrorCategory`, `ErrorResponse`, `HealthResponse`, `Page`, `PagedResponse`, `PaginationMeta`, `SENSITIVE_FIELD_NAMES`, `VersionResponse`, `escape_md_cell`, `extract_page`, `format_error_markdown`, `format_paged_markdown`, `is_safe_http_url`, `parse_error_payload`, `redact_secrets`, `sanitize_validation_errors`.
  - Extra `[fastmcp]` (`npc_lib_output_kit.fastmcp.__all__`, 5 símbolos): `McpErrorHandlingMiddleware`, `build_mcp_error_result`, `configure_fastmcp_logging`, `mcp_tool_error_handler`, `register_operational_routes`.
- **Adopción por arquetipo**:
  - **FastAPI (`svc`/`bff`)**: adoptado indirectamente vía `npc-lib-fastapi-kit` (declarar `npc-lib-output-kit` en `[tool.uv.sources]`).
  - **FastMCP (`mcp`)**: instalar `npc-lib-output-kit[fastmcp]>=0.1.0` para `/health`, `/version`, logging `stderr` y manejo controlado de errores de tools.
  - **Worker / CLI**: instalar el núcleo base opcionalmente para parseo/renderizado seguro de salidas.
- **Exclusiones**: bootstrapping HTTP de FastAPI, `Dockerfile`/runtime propio, lectura implícita de `.env` (`[S1]`) y reglas o prefijos de proyectos consumidores (`[D1]`).
- **Nota de deprecación (`v0.2.0`)**: el extra opcional `npc-lib-output-kit[fastmcp]` emite `DeprecationWarning` y se mantiene solo por compatibilidad hacia atrás (`[D2]`). Migrar servidores `FastMCP` a **`npc-lib-fastmcp-kit`**.

---

### 4.8 `npc-lib-fastmcp-kit`

- **Historia**: `NPC-8` · **Capa**: `lib` (`[A2]`)
- **Paquete Python objetivo**: `npc_lib_fastmcp_kit` (repositorio privado `github.com/alejandrohenriquez/npc-lib-fastmcp-kit`)
- **Versión publicada**: `0.1.0` (`v0.1.0`)
- **Dependencias runtime**: `fastmcp>=4.2.0`, `pydantic>=2.14.1`, `pydantic-settings>=2.0.0`, **`npc-lib-output-kit>=0.1.0`** (núcleo puro, sin `[fastmcp]`). Integración estrictamente opcional con `npc-lib-observability`. Compatible con `Python >=3.12`.
- **Propósito**: Contraparte canónica de `npc-lib-fastapi-kit` para servidores `FastMCP` (`mcp`): factory/runner (`stdio`, `streamable-http`, `sse`), `BaseMcpSettings` parametrizable (cero `.env`), `/health`/`/ready` (acotado)/`/version`, `SkillsDirectoryProvider` opcional, logging `stderr`, W3C `traceparent` (HTTP + por tool) y manejo seguro de errores de tools MCP (`[A3]`, `[A5]`, `[A6]`, `[D1]`, `[D2]`, `[S1]`, `[S4]`).
- **Superficie de API pública (`npc_lib_fastmcp_kit.__all__`, 35 símbolos)**: 18 propios (`BaseMcpSettings`, `Environment`, `LogLevel`, `McpErrorHandlingMiddleware`, `McpTraceContextMiddleware`, `McpTransport`, `build_asgi_trace_middleware`, `build_mcp_error_result`, `configure_fastmcp_logging`, `create_mcp_server`, `mcp_settings_config`, `mcp_tool_error_handler`, `register_operational_routes`, `run_mcp_server`, `validate_directory_path`, `validate_http_url`, `validate_port`, `validate_positive_finite_float`) + 17 re-exportados de `npc-lib-output-kit`.
- **Migración desde `npc-lib-output-kit[fastmcp]`**: reemplazar la dependencia por `npc-lib-fastmcp-kit>=0.1.0` (manteniendo `npc-lib-output-kit` en `[tool.uv.sources]`) y cambiar imports de `npc_lib_output_kit.fastmcp` a `npc_lib_fastmcp_kit`.

---

## 5. Sinergia Transversal y Composición en Runtime

Aunque cada `npc-lib-*` mantiene autonomía e independencia de despliegue (sin acoplarse a otras librerías salvo la integración opcional `npc-lib-fastapi-kit` → `npc-lib-observability`), su diseño conjunto permite que cualquier servicio Python (`P12NT`, `OPENDATA`, `NPF`) componga trazabilidad, HTTP y persistencia de extremo a extremo sin duplicar infraestructura:

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Consumidor / BFF
    participant App as Servicio FastAPI Consumidor
    participant Kit as npc-lib-fastapi-kit
    participant Obs as npc-lib-observability
    participant Client as npc-lib-web-client
    participant DB as npc-lib-persistence

    Caller->>App: HTTP Request (con o sin traceparent)
    App->>Obs: TraceContextMiddleware extrae o genera W3C traceparent
    Note over Obs: Almacena traceparent en traceparent_ctx (ContextVar)
    App->>Kit: Routing + BodySizeLimitMiddleware + BaseServiceSettings (env_prefix)
    App->>DB: get_session() / transaction() via DatabaseProtocol (sin DDL en lifespan)
    DB-->>App: AsyncSession (SQLAlchemy Async / SQLModel)
    App->>Client: ServiceAdapter._call() / WebClient.execute(headers=...)
    Client->>Obs: header_provider -> get_traceparent_header()
    Obs-->>Client: {"traceparent": "00-..."}
    Client-->>App: Payload validado (JsonValue / str / bytes / None 204) + log JSON Zero-PII
    alt Error de dominio
        App-->>Kit: raise DomainError(category=ErrorCategory.*, headers=...)
        Kit-->>Caller: HTTP RFC 9110 + ErrorResponse sanitizado
    else Exito
        App-->>Obs: HTTP 2xx + header traceparent en respuesta
        Obs-->>Caller: Respuesta correlacionada
    end
```

### Matriz de Responsabilidades y Fronteras

| Capacidad | Responsable `NPC` | Responsable Servicio Consumidor |
| :--- | :--- | :--- |
| Configuración base (`environment`, `log_level`, `service_name`) y validadores | `npc-lib-fastapi-kit` (`BaseServiceSettings` sin `.env`, `parse_cors_origins`) | Subclase con `env_prefix` propio + variables específicas de dominio |
| Logging JSON, redacción de secretos/DSN y correlación W3C `traceparent` | `npc-lib-observability` | Invocación en *composition root* + nombres de eventos de negocio Zero-PII |
| Contratos canónicos de salida, parsers tolerantes, redacción de secretos, renderers Markdown y helpers opcionales `[fastmcp]` | `npc-lib-output-kit` (re-exportado por `npc-lib-fastapi-kit`) | Esquemas de negocio, mensajes de usuario y wiring en `create_app` / `FastMCP` |
| Factory FastAPI, handlers `422`, `BodySizeLimitMiddleware`, `/health`/`/ready`/`/version`, `PagedResponse`, primitivas de borde (`rate-limit`, CSRF, `HttpOnly`, guardas) y extra `[auth]` (`v2.2.0`) | `npc-lib-fastapi-kit` | Routers `/api/v1/*`, flujos JWT/OAuth2/RBAC (`[S2]`), stores distribuidos Redis/BD (`RateLimitStorePort`, `TokenRevocationStorePort`), DTOs de negocio |
| Factory/runner FastMCP (`stdio`/`http`/`sse`), `BaseMcpSettings`, `/health`/`/ready`/`/version`, logging `stderr`, `traceparent` y errores de tools | `npc-lib-fastmcp-kit` | Tools/resources/prompts de negocio y delegación a `svc` |
| Cliente HTTP declarativo (`web_client.yaml`, `headers` por llamada, retries idempotentes, paginación `data`+`meta`/`items`) | `npc-lib-web-client` | Archivo `web_client.yaml`, env vars `<PREFIX>_<SVC>_*`, mappers y puertos de dominio |
| Motor async SQLAlchemy/`asyncpg` (+ extra `[sqlmodel]`), `DatabaseProtocol`, `transaction()`, `read_only`, `TimestampMixin`, `async_init_db` | `npc-lib-persistence` | Modelos 3FN (`[S5]`), migraciones reversibles (`[S3]`), repositorios |

---

## 6. Límites del Catálogo: Absorciones, Fase 2 y Exclusiones

1. **Absorbido en Fase 1 — `p12nt-lib-settings`**: descartado como repositorio independiente por violar `[A3]` (<50 LOC); sus contratos (`BaseServiceSettings`, `Environment`, `LogLevel`) se absorbieron en `npc-lib-fastapi-kit` (`NPC-3`) eliminando el prefijo `P12NT_` y la carga implícita de `.env` (`[D1]`, `[S1]`).
2. **Fase 2 — Publicadas y adoptadas (`2026-12-30`)**:
   - **`npc-lib-messaging` (`v0.1.0`)**: extraída y desacoplada desde `p12nt-lib-messaging`; declarada formalmente en `pyproject.toml`/`uv.lock` y adoptada en `p12nt-svc-gov-calendar`, `p12nt-svc-inst-planning` y `p12nt-svc-resources`.
   - **`npc-lib-model-client` (`v0.2.0`)**: migrada sobre el historial existente de `alejandrohenriquez/npc-lib-model-client` (preservando el tag legado `v0.1.0`, `0` CVEs); adoptada en `p12nt-svc-alignment-ai`, eliminando la última referencia `DEPENDENCIES_SSH_KEY` en los 20/20 workflows de `proyecto-12nt`.
3. **Exclusiones definitivas (`CONSTITUTION.md v2.0.0`, `[A7]`)**:
   - **`npc-template-lib` y `npc-template-svc` (plantillas Copier)**: **descartadas**. Evidencia empírica: `0/4` repos en `NPF` y `0/5` en `OPENDATA` usan Copier, mientras en `P12NT` generó rutas `_src_path` no portables, deriva de versiones y alto costo de mantenimiento. La gobernanza reside en `<prefix>-doc-constitution` + `npf-project-bootstrap`, el código reutilizable en `npc-lib-*` y los workflows de CI/tagging en GitHub Reusable Workflows o referencias técnicas.
   - **`p12nt-template-web`**: **descartada** (acoplada a JS/JSX, Lexical, temas Sepia/Neón y sin TypeScript/Tailwind/Playwright/Stitch).
