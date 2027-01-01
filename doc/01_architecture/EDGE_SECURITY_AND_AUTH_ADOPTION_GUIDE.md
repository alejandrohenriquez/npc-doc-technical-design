# Guía de Adopción: Seguridad de Borde y Extra Opcional `[auth]` (`npc-lib-fastapi-kit`)

> **Proyecto**: NP Common (`NPC`)
> **Constitución vigente**: [`npc-doc-constitution/CONSTITUTION.md`](../../../npc-doc-constitution/CONSTITUTION.md) (`v2.0.0` — `[D1]`, `[D2]`, `[A1]`, `[A3]`, `[A5]`, `[S1]`, `[S2]`, `[S6]`, `[S7]`, `[Q5]`, `[Q6]`)
> **Capacidades productoras integradas en `develop`**: `edge-security` (`NPC-11.1`) y `optional-auth` (`NPC-12.1`) en `npc-lib-fastapi-kit` (pendientes de promoción en `release/v2.2.0`)
> **Ámbito**: Referencia técnica 1:1 de los **42 símbolos** exportados en `npc_lib_fastapi_kit.__all__`, invariantes de seguridad de borde, uso seguro del extra opcional `[auth]` con `asyncio.to_thread`, auditoría Zero-PII y matriz separada de adopción por proyecto consumidor.

---

## 1. Versionado SemVer (`v2.1.0` → `v2.2.0`) y Pines Inmutables

La rama `main` publicada de `npc-lib-fastapi-kit` permanece en **`v2.1.0`** (`19` símbolos base). Las capacidades de seguridad de borde (`NPC-11.1`, `15` símbolos) y el extra opcional `[auth]` + auditoría Zero-PII (`NPC-12.1`, `8` símbolos) están integradas en `develop` listas para **`release/v2.2.0`** (`MINOR`, `42` símbolos totales).

| Versión | Estado Gitflow (`[Q6]`) | Incremento SemVer (`[Q5]`) | Símbolos en `__all__` | Cambios en `[project].dependencies` | Extra opcional `[auth]` |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **`v2.1.0`** | Publicada en `main` | Base | `19` | `pydantic`, `pydantic-settings`, `fastapi`, `npc-lib-output-kit` | No disponible |
| **`v2.2.0`** | Integrada en `develop` (pendiente `release/v2.2.0`) | **`MINOR`** (compatible hacia atrás) | **`42`** (`19` + `15` + `8`) | **Ninguno** (mismas 4 dependencias base) | `auth = ["argon2-cffi>=23.1.0"]` |

### 1.1 Instalación Inmutable con `uv` (`[tool.uv.sources]`)

Los consumidores fijan tags SemVer inmutables sobre SSH (`[D2]`, `[S7]`) y declaran siempre **`npc-lib-output-kit`** (`v0.2.0` en `main`) para resolver las re-exportaciones y `redact_secrets`:

```toml
# Consumidores que solo usan bootstrapping FastAPI y/o seguridad de borde (sin Argon2id):
[project]
requires-python = ">=3.12"
dependencies = [
    "npc-lib-fastapi-kit>=2.2.0",
]

[tool.uv.sources]
npc-lib-fastapi-kit = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-fastapi-kit.git", tag = "v2.2.0" }
npc-lib-output-kit = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-output-kit.git", tag = "v0.2.0" }
```

Para servicios que verifican contraseñas con `Argon2idPasswordVerifier`, activar el extra opcional `[auth]`:

```toml
[project]
requires-python = ">=3.12"
dependencies = [
    "npc-lib-fastapi-kit[auth]>=2.2.0",
]

[tool.uv.sources]
npc-lib-fastapi-kit = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-fastapi-kit.git", tag = "v2.2.0" }
npc-lib-output-kit = { git = "ssh://git@github.com/alejandrohenriquez/npc-lib-output-kit.git", tag = "v0.2.0" }
```

> **Aislamiento de importación perezosa (*lazy import*)**:
> - `import npc_lib_fastapi_kit` **no** importa `argon2` en `sys.modules`.
> - Las utilidades *pure-stdlib* de `optional-auth` (`TokenRevocationStorePort`, `InMemoryRevokedTokenStore`, `normalize_login_identifier`, `validate_argon2id_hash_format`, `build_auth_audit_event`, `DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS`, `FORBIDDEN_AUDIT_FIELDS`) funcionan sin instalar `[auth]`.
> - `Argon2idPasswordVerifier()` carga `argon2` dentro de `__init__`; si falta `argon2-cffi`, lanza `ImportError("argon2-cffi is required for Argon2idPasswordVerifier. Install optional extra 'npc-lib-fastapi-kit[auth]'.")`.
> - Mientras `release/v2.2.0` no se promocione a `main`, el tag publicado en el catálogo sigue siendo `v2.1.0`.

---

## 2. Superficie Completa de API Pública (`42` Símbolos en `__all__`)

Todos los símbolos se importan exclusivamente desde la raíz `npc_lib_fastapi_kit`:

| Grupo / Cambio | Cantidad | Símbolos (`npc_lib_fastapi_kit.__all__`) |
| :--- | :---: | :--- |
| **Base (`v2.1.0`)** | `19` | `BaseServiceSettings`, `BodySizeLimitMiddleware`, `DomainError`, `Environment`, `ErrorCategory`, `ErrorResponse`, `HealthResponse`, `LogLevel`, `Page`, `PagedResponse`, `PaginationMeta`, `STANDARD_ERROR_RESPONSES`, `VersionResponse`, `create_app`, `error_responses`, `parse_cors_origins`, `service_settings_config`, `validate_http_url`, `validate_positive_finite_float` |
| **Seguridad de Borde (`NPC-11.1`)** | `15` | `CookiePolicy`, `InMemoryRateLimitStore`, `RateLimitDecision`, `RateLimitPolicy`, `RateLimitStorePort`, `SameSite`, `clear_httponly_cookie`, `create_csrf_dependency`, `create_rate_limit_dependency`, `extract_client_ip`, `extract_request_origin`, `set_httponly_cookie`, `validate_auth_enabled_in_production`, `validate_production_secret`, `verify_csrf_origin` |
| **Extra `[auth]` y Auditoría Zero-PII (`NPC-12.1`)** | `8` | `Argon2idPasswordVerifier`, `DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS`, `FORBIDDEN_AUDIT_FIELDS`, `InMemoryRevokedTokenStore`, `TokenRevocationStorePort`, `build_auth_audit_event`, `normalize_login_identifier`, `validate_argon2id_hash_format` |

---

## 3. Primitivas de Seguridad de Borde (`NPC-11.1`)

### 3.1 Rate Limiting y Extracción de IP detrás de Proxies Confiables

#### Contratos de dominio (`pure-stdlib`, sin importar FastAPI)

```python
@dataclass(frozen=True, slots=True)
class RateLimitPolicy:
    max_requests: int
    window_seconds: float
    scope: str = "default"
    message: str = "Rate limit exceeded"
    code: str = "RATE_LIMITED"

@dataclass(frozen=True, slots=True)
class RateLimitDecision:
    allowed: bool
    limit: int
    remaining: int
    retry_after_seconds: int

class RateLimitStorePort(Protocol):
    async def consume(self, key: str, policy: RateLimitPolicy) -> RateLimitDecision: ...
    async def reset(self, key: str | None = None) -> None: ...
```

- **Validación de `RateLimitPolicy`**: exige `max_requests >= 1` (rechaza `bool`), `window_seconds > 0` finito (rechaza `bool`, `NaN`, `inf`) y `scope` string no vacío tras `strip()`.

#### Store en memoria acotado (`InMemoryRateLimitStore`)

```python
class InMemoryRateLimitStore(RateLimitStorePort):
    def __init__(
        self,
        *,
        max_entries: int = 10_000,
        clock: Callable[[], float] | None = None,
    ) -> None: ...

    async def consume(self, key: str, policy: RateLimitPolicy) -> RateLimitDecision: ...
    async def reset(self, key: str | None = None) -> None: ...

    @property
    def entry_count(self) -> int: ...
```

- **Semántica de ventana deslizante**: almacena `OrderedDict` indexado por `f"{policy.scope}:{key}"` protegido con `asyncio.Lock()`. Por defecto usa `time.monotonic`; acepta `clock` inyectable para pruebas deterministas.
- **Evicción acotada**: al alcanzar `max_entries` (`>= 1`, sin `bool`), purga primero los buckets expirados (`expires_at <= now`) y solo si persiste en límite evicta el más antiguo con `popitem(last=False)`. Nunca registra en logs claves crudas ni direcciones IP.
- **Reset selectivo**: `reset(None)` limpia todos los buckets; `reset("client-1")` (sin `":"`) elimina tanto `"client-1"` exacto como cualquier bucket terminado en `":client-1"`.

#### Extracción confiable de IP (`extract_client_ip`) y dependencia FastAPI (`create_rate_limit_dependency`)

```python
def extract_client_ip(
    request: Request,
    *,
    trusted_proxies: Collection[str] = (),
) -> str: ...

def create_rate_limit_dependency(
    policy: RateLimitPolicy,
    *,
    store: RateLimitStorePort | None = None,
    key_extractor: Callable[[Request], str] | None = None,
    trusted_proxies: Collection[str] = (),
) -> Callable[[Request], Awaitable[RateLimitDecision]]: ...
```

- **Comportamiento de `trusted_proxies` (de derecha a izquierda)**:
  1. Valida cada entrada al instante con `ipaddress.ip_network(entry, strict=False)`. Cualquier cadena vacía, `"*"` o CIDR inválido lanza `ValueError` de forma anticipada (*fail-fast* en `create_rate_limit_dependency` antes de recibir tráfico HTTP).
  2. Si `trusted_proxies` está vacío, o la IP del *peer* (`request.client.host`) no pertenece a ninguna red confiable, ignora `X-Forwarded-For` y devuelve `peer` (o `"unknown"` si falta `request.client`).
  3. Solo cuando `peer` es confiable y existe `X-Forwarded-For`, recorre las IPs válidas **de derecha a izquierda** y devuelve el primer salto que **no** pertenezca a `trusted_proxies`. Si todos los saltos son confiables, devuelve la IP válida más a la izquierda.
- **Respuesta HTTP 429**: cuando `decision.allowed` es `False`, `create_rate_limit_dependency` lanza `DomainError(message=policy.message, code=policy.code, category=ErrorCategory.RATE_LIMITED, headers={"Retry-After": str(decision.retry_after_seconds)})`, produciendo HTTP `429`, `ErrorResponse` JSON y cabecera `Retry-After >= 1` (preservando `traceparent` cuando `TraceContextMiddleware` está activo).

---

### 3.2 Protección CSRF por `Origin` / `Referer`

```python
def extract_request_origin(request: Request) -> str | None: ...

def verify_csrf_origin(
    request: Request,
    allowed_origins: Sequence[str],
    allowed_origin_regex: str | None = None,
    *,
    cookie_name: str | None = None,
    require_on_missing_cookie: bool = False,
) -> None: ...

def create_csrf_dependency(
    allowed_origins: Sequence[str],
    allowed_origin_regex: str | None = None,
    *,
    cookie_name: str | None = None,
    require_on_missing_cookie: bool = False,
) -> Callable[[Request], None]: ...
```

- **Precedencia de cabeceras en `extract_request_origin`**:
  - Si `Origin` está presente, **solo** evalúa `Origin` (nunca hace *fallback* a `Referer` si `Origin` es `"null"`, malformado, tiene credenciales embebidas o incluye path/query/fragmento distintos de `"/"`).
  - Solo inspecciona `Referer` cuando `Origin` está ausente, removiendo path/query/fragmento y normalizando a `scheme://netloc` en minúsculas (`http`/`https` únicamente).
- **Invariantes de `verify_csrf_origin` y `create_csrf_dependency`**:
  - Omite métodos seguros (`GET`, `HEAD`, `OPTIONS`, `TRACE`).
  - Si `cookie_name` está configurado y la cookie está ausente en `request.cookies`, omite la validación cuando `require_on_missing_cookie=False`; para rutas de login/bootstrap sensibles a **login-CSRF**, fijar `require_on_missing_cookie=True`.
  - Rechaza `"*"` en `allowed_origins` mediante `parse_cors_origins(..., allow_wildcard=False)` (validado de forma anticipada al construir `create_csrf_dependency`).
  - Si se proporciona `allowed_origin_regex`, usa `fullmatch` exacto sobre el origen normalizado.
  - Ante fallo lanza `DomainError(message="CSRF origin validation failed", code="CSRF_FORBIDDEN", category=ErrorCategory.FORBIDDEN)` (HTTP `403`, `ErrorResponse`).

---

### 3.3 Cookies `HttpOnly` Simétricas

```python
SameSite = Literal["lax", "strict"]

@dataclass(frozen=True, slots=True)
class CookiePolicy:
    name: str
    path: str = "/"
    domain: str | None = None
    secure: bool = True
    samesite: SameSite = "lax"
    max_age: int | None = None
    httponly: Literal[True] = True

def set_httponly_cookie(
    response: Response,
    policy: CookiePolicy,
    value: str,
    *,
    max_age: int | None = None,
) -> None: ...

def clear_httponly_cookie(response: Response, policy: CookiePolicy) -> None: ...
```

- **`CookiePolicy`**: valida que `name` sea string no vacío sin espacios, caracteres de control, `";"` ni `"="`, que `path` inicie con `"/"`, `samesite` sea `"lax"` o `"strict"`, `max_age` sea `None` o entero `>= 0` (sin `bool`), y `httponly is True`.
- **Inyección y simetría**: `set_httponly_cookie` rechaza `value` vacío o con `\r`, `\n`, `\x00` y `max_age` inválido (`< 0` o `bool`) antes de emitir `Set-Cookie`. `clear_httponly_cookie` emite `value=""`, `max_age=0`, `expires=0` conservando exactamente `path`, `domain`, `secure`, `samesite` y `httponly=True` para asegurar expiración en el navegador.

---

### 3.4 Guardas *Fail-Fast* de Producción

```python
def validate_production_secret(
    value: str | None,
    *,
    environment: str,
    forbidden_defaults: Collection[str] = (),
    min_bytes: int = 32,
    field_name: str = "secret",
) -> str: ...

def validate_auth_enabled_in_production(
    auth_enabled: bool,
    *,
    environment: str,
    field_name: str = "auth_enabled",
) -> bool: ...
```

- En `staging` o `production` (insensible a mayúsculas y espacios):
  - `validate_production_secret` exige `min_bytes` (`>= 1`, sin `bool`) en UTF-8 y compara contra `forbidden_defaults` (exacto y en minúsculas) mediante `hmac.compare_digest`. Los mensajes de `ValueError` citan `field_name` sin filtrar el valor recibido ni los literales prohibidos.
  - `validate_auth_enabled_in_production` exige que `auth_enabled` sea `bool` y `True` en `staging`/`production` (permite `False` en `development`).

---

## 4. Extra Opcional `[auth]` y Auditoría Zero-PII (`NPC-12.1`)

### 4.1 Verificación de Contraseñas Argon2id (`Argon2idPasswordVerifier`)

```python
class Argon2idPasswordVerifier:
    def __init__(
        self,
        *,
        time_cost: int = 3,
        memory_cost: int = 65536,
        parallelism: int = 4,
        hash_len: int = 32,
        salt_len: int = 16,
    ) -> None: ...

    def hash_password(self, password: str) -> str: ...
    def verify_and_check_rehash(
        self, password: str, password_hash: str | None
    ) -> tuple[bool, bool]: ...
    def verify_password(
        self, password: str, password_hash: str | None
    ) -> bool: ...
```

- **Parámetros y seguridad**: exige enteros `>= 1` (sin `bool`) y fuerza `argon2.Type.ID`. Precalcula un `_dummy_hash` al instanciar para ejecutar verificación de tiempo constante cuando `password` es vacío/no-`str`, `password_hash` es `None` o no cumple el formato estricto `$argon2id$`.
- **`hash_password`**: rechaza `password` vacío o no-`str` sin aplicar `strip()` sobre la contraseña.
- **`verify_and_check_rehash`**: retorna `(matched, needs_rehash)`. Cuando `matched` es `True` y `needs_rehash` es `True` (hash heredado con parámetros menores), el servicio debe re-hashear y persistir la nueva credencial.
- **Regla obligatoria de *event loop* (`asyncio.to_thread`)**: los métodos de `Argon2idPasswordVerifier` son operaciones síncronas intensivas en CPU y memoria. En rutas o dependencias `async def` de FastAPI, envolverlos **siempre** con `await asyncio.to_thread(...)`:

```python
matched, needs_rehash = await asyncio.to_thread(
    verifier.verify_and_check_rehash,
    plain_password,
    stored_hash,
)
if matched and needs_rehash:
    upgraded_hash = await asyncio.to_thread(verifier.hash_password, plain_password)
```

---

### 4.2 Normalización de Identificadores y Validación PHC (`pure-stdlib`)

```python
def normalize_login_identifier(identifier: str) -> str: ...
def validate_argon2id_hash_format(password_hash: str) -> str: ...
```

- `normalize_login_identifier`: rechaza no-`str`, `\r`, `\n`, `\x00` (antes de `strip()`) y cadenas vacías; retorna `identifier.strip().lower()`.
- `validate_argon2id_hash_format`: rechaza no-`str` y `\r`, `\n`, `\x00` antes de `strip()`, valida coincidencia completa contra el formato PHC `$argon2id$v=<v>$m=<m>,t=<t>,p=<p>$<salt>$<hash>` (rechazando `$argon2i$`, `$argon2d$`, `$2b$` o texto plano) y **nunca** incluye el hash recibido en `ValueError`.

---

### 4.3 Revocación Acotada de Tokens (`TokenRevocationStorePort` e `InMemoryRevokedTokenStore`)

```python
class TokenRevocationStorePort(Protocol):
    async def revoke(self, jti: str, expires_at: float | datetime) -> None: ...
    async def is_revoked(self, jti: str) -> bool: ...
    async def purge_expired(self) -> int: ...

class InMemoryRevokedTokenStore(TokenRevocationStorePort):
    def __init__(
        self,
        *,
        max_entries: int = 100_000,
        clock: Callable[[], float] | None = None,
    ) -> None: ...

    async def revoke(self, jti: str, expires_at: float | datetime) -> None: ...
    async def is_revoked(self, jti: str) -> bool: ...
    async def purge_expired(self) -> int: ...

    @property
    def entry_count(self) -> int: ...
```

- **Semántica de expiración y capacidad**:
  - `expires_at` acepta `float`/`int` epoch finito (no `bool`) o `datetime` (si es *naive*, se interpreta como UTC).
  - Si `exp <= now`, `revoke` omite la inserción y remueve cualquier entrada previa de `jti`.
  - `is_revoked` borra perezosamente entradas expiradas al consultarlas (`exp <= now`).
  - `purge_expired()` elimina todas las entradas vencidas en una sola lectura del reloj y retorna el conteo eliminado.
  - Al alcanzar `max_entries`, purga expirados antes de evictar el más antiguo (`popitem(last=False)`). Nunca registra valores `jti` en logs.

---

### 4.4 Constructor de Eventos de Auditoría Zero-PII (`build_auth_audit_event`)

```python
DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS: frozenset[str] = frozenset({
    "auth_method",
    "client_id",
    "endpoint",
    "http_status",
    "jti_prefix",
    "method",
    "mfa_used",
    "needs_rehash",
    "provider",
    "retry_after_seconds",
    "role",
    "scope",
    "session_id",
    "tenant_id",
})

FORBIDDEN_AUDIT_FIELDS: frozenset[str]  # SENSITIVE_FIELD_NAMES | {"address", "client_ip", "csrf_token", "dni", "email", "full_name", "id_token", "ip", "jwt", "passwd", "phone", "pwd", "raw_ip", "rut", "set_cookie", "ssn"}

def build_auth_audit_event(
    event: str,
    result: str,
    *,
    actor_ref: str | None = None,
    reason: str | None = None,
    ip_hash_or_redacted: str | None = None,
    metadata: Mapping[str, Any] | None = None,
    allowed_metadata_fields: frozenset[str] | None = None,
    timestamp: datetime | None = None,
) -> dict[str, str | int | float | bool]: ...
```

- **Reglas estrictas Zero-PII (`[S6]`)**:
  - `event` y `result` deben ser strings no vacíos tras `strip()`.
  - `timestamp` se emite siempre en UTC ISO-8601 terminado en `"Z"` (por defecto `datetime.now(UTC)`).
  - Todos los campos string del sobre (`event`, `result`, `actor_ref`, `reason`, `ip_hash_or_redacted`) y los metadatos string permitidos pasan por `redact_secrets` de `npc_lib_output_kit.domain.redaction`.
  - **Lista blanca *fail-closed* de metadatos**: solo acepta claves presentes en `allowed_metadata_fields` (por defecto las 14 de `DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS`) con valores escalares planos y finitos (`bool`, `int`, `float` finito, `str` redactado). Descarta `None`, `dict`, `list`, `bytes`, `NaN` e `inf`.
  - **Bloqueo absoluto de PII y sobrescritura**: las claves de `FORBIDDEN_AUDIT_FIELDS` (comparación insensible a mayúsculas) y las claves reservadas del sobre (`timestamp`, `event`, `result`, `actor_ref`, `reason`, `ip_hash_or_redacted`) **siempre** se descartan aunque el llamador las incluya en `allowed_metadata_fields`.
  - **Regla crítica sobre `session_id`**: colocar únicamente un identificador opaco de fila o correlación en `session_id`, **nunca** el valor crudo de la cookie de sesión ni un *bearer token*.

---

## 5. Receta Agnóstica Completa (`MYAPP_` y `https://app.example.com`)

```python
import asyncio
from datetime import UTC, datetime, timedelta

from fastapi import APIRouter, Depends, Response
from pydantic import Field

from npc_lib_fastapi_kit import (
    Argon2idPasswordVerifier,
    BaseServiceSettings,
    CookiePolicy,
    InMemoryRateLimitStore,
    InMemoryRevokedTokenStore,
    RateLimitPolicy,
    build_auth_audit_event,
    clear_httponly_cookie,
    create_app,
    create_csrf_dependency,
    create_rate_limit_dependency,
    normalize_login_identifier,
    service_settings_config,
    set_httponly_cookie,
    validate_auth_enabled_in_production,
    validate_production_secret,
)


class MyAppSettings(BaseServiceSettings):
    model_config = service_settings_config(env_prefix="MYAPP_")

    auth_enabled: bool = True
    session_secret: str = Field(default="dev-only-placeholder-do-not-use-prod")


settings = MyAppSettings()
_validated_secret = validate_production_secret(
    settings.session_secret,
    environment=settings.environment,
    forbidden_defaults=("dev-only-placeholder-do-not-use-prod",),
    min_bytes=32,
    field_name="session_secret",
)
_auth_enabled = validate_auth_enabled_in_production(
    settings.auth_enabled,
    environment=settings.environment,
)

rate_store = InMemoryRateLimitStore(max_entries=10_000)
revocation_store = InMemoryRevokedTokenStore(max_entries=100_000)
verifier = Argon2idPasswordVerifier()

login_rate_limit = create_rate_limit_dependency(
    RateLimitPolicy(max_requests=5, window_seconds=60.0, scope="auth"),
    store=rate_store,
    trusted_proxies=("10.0.0.0/8",),
)
login_csrf = create_csrf_dependency(
    allowed_origins=["https://app.example.com"],
    cookie_name="session_id",
    require_on_missing_cookie=True,
)
logout_csrf = create_csrf_dependency(
    allowed_origins=["https://app.example.com"],
    cookie_name="session_id",
    require_on_missing_cookie=False,
)
session_cookie = CookiePolicy(
    name="session_id",
    path="/",
    secure=True,
    samesite="lax",
    max_age=3600,
)

router = APIRouter(prefix="/auth")


@router.post("/login", dependencies=[Depends(login_rate_limit), Depends(login_csrf)])
async def login(
    raw_identifier: str,
    plain_password: str,
    response: Response,
) -> dict[str, object]:
    _normalized_id = normalize_login_identifier(raw_identifier)
    stored_hash: str | None = None  # Resolver desde repositorio del consumidor
    actor_ref = "usr-opaque-ref"

    matched, needs_rehash = await asyncio.to_thread(
        verifier.verify_and_check_rehash,
        plain_password,
        stored_hash,
    )
    if matched and needs_rehash:
        _new_hash = await asyncio.to_thread(verifier.hash_password, plain_password)

    if matched:
        set_httponly_cookie(response, session_cookie, "opaque-session-token")

    audit_event = build_auth_audit_event(
        "auth.login",
        "success" if matched else "failure",
        actor_ref=actor_ref if matched else None,
        reason=None if matched else "invalid_credentials",
        metadata={
            "auth_method": "password",
            "needs_rehash": needs_rehash,
            "session_id": "sess-row-opaque-01",
        },
    )
    return {"ok": matched, "audit_event": audit_event}


@router.post("/logout", dependencies=[Depends(logout_csrf)])
async def logout(response: Response, jti: str) -> dict[str, bool]:
    await revocation_store.revoke(jti, datetime.now(UTC) + timedelta(hours=1))
    clear_httponly_cookie(response, session_cookie)
    return {"ok": True}


app = create_app(
    title="my-service",
    version="0.1.0",
    cors_origins=settings.cors_origins,
    environment=settings.environment,
    max_request_body_bytes=1_048_576,
)
app.include_router(router)
```

---

## 6. Matriz de Adopción por Proyecto Consumidor

> Esta matriz consolida la planificación por ecosistema consumidor separada de la API agnóstica de `npc-lib-fastapi-kit` (`[D1]`). Las capacidades que exceden las primitivas compartidas (emisión/validación JWT, OAuth2, políticas RBAC y stores distribuidos en Redis/PostgreSQL) permanecen bajo responsabilidad del servicio consumidor.

| Proyecto / Historias | Alcance de Adopción | Pines `[tool.uv.sources]` y Restricciones |
| :--- | :--- | :--- |
| **`NPF` (`NPF-125`, `NPF-126`)** | **Opt-in condicionado a `NPF [A1]`**. El núcleo de NP Factory (`npf-*`) es autocontenido por mandato constitucional (`NPF [A1]`); no existe acoplamiento obligatorio hacia `npc-lib-fastapi-kit`. Cualquier adopción de guardas de borde o `[auth]` en `NPF-125`/`NPF-126` debe decidirse explícitamente mediante ADR en `npf-doc-technical-design`. | Si se aprueba ADR opt-in tras `release/v2.2.0`: fijar `npc-lib-fastapi-kit[auth]` (`tag = "v2.2.0"`) + `npc-lib-output-kit` (`tag = "v0.2.0"`) respetando `env_prefix="NPF_"` y sin alterar el autocontenido del resto de `npf-*`. |
| **`OPENDATA` (`OPENDATA-37`, `OPENDATA-38`)** | **Adopción directa en `BFF` / `svc`**. Integrar `create_rate_limit_dependency` (`trusted_proxies` configurado por entorno), `create_csrf_dependency` (`require_on_missing_cookie=True` en login), `CookiePolicy`/`set_httponly_cookie`/`clear_httponly_cookie`, `validate_production_secret`/`validate_auth_enabled_in_production`, `Argon2idPasswordVerifier` vía `asyncio.to_thread`, `InMemoryRevokedTokenStore` y `build_auth_audit_event`. | Fijar `npc-lib-fastapi-kit[auth]` (`tag = "v2.2.0"` cuando se promocione `release/v2.2.0`) + `npc-lib-output-kit` (`tag = "v0.2.0"`), usando `env_prefix="OPENDATA_"` sin lectura implícita de `.env` (`[S1]`). |
| **`P12NT` (`P12NT-94`)** | **Migración progresiva desde lógica local de borde/auth**. Reemplazar implementaciones locales de rate limiting en memoria, validación CSRF por `Origin`, helpers de cookies `HttpOnly`, validadores de secretos de producción y verificación Argon2id en BFF/`svc` por las primitivas de `npc-lib-fastapi-kit`. | Fijar `npc-lib-fastapi-kit[auth]` (`tag = "v2.2.0"` cuando se promocione `release/v2.2.0`) + `npc-lib-output-kit` (`tag = "v0.2.0"`), manteniendo `env_prefix="P12NT_"` explícito y flujo Gitflow (`feature/*`, `[Q6]`). |
