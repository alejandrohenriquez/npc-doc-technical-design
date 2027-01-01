# Glosario de Dominio — NP Common (`NPC`)

Define el lenguaje ubicuo oficial del proyecto **NPC** para especificaciones, historias de usuario y contratos entre servicios.

| Término (Negocio) | Identificador (Código) | Definición |
| :--- | :--- | :--- |
| **Librería Compartida Agnóstica** | `npc-lib-<nombre>` | Paquete Python `>=3.12` sin dominio ni prefijos hardcodeados de proyectos consumidores, sin lectura implícita de `.env`, empaquetado con `uv_build`, `py.typed` y `__all__` explícito. |
| **Prefijo de Entorno Configurable** | `env_prefix` | Parámetro explícito inyectado por el consumidor (p. ej. `P12NT_`, `OPENDATA_`, `NPF_`) para resolver variables de entorno sin acoplar librerías comunes a un proyecto específico. |
| **Catálogo Declarativo de Cliente HTTP** | `web_client.yaml` | Especificación YAML de servicios, endpoints, timeouts, políticas de error y reintentos consumida por `npc-lib-web-client` e indexada por `npf-wrk-core-manager`. |
| **Proyecto Consumidor** | `<KEY>` / `<prefix>` | Cualquier proyecto gestionado por NP Factory (`P12NT`, `OPENDATA`, `NPF` u otros) que consume versiones fijadas/etiquetadas (`vX.Y.Z`) de `npc-lib-*`. |
| **Contratos Canónicos de Salida** | `npc-lib-output-kit` | Núcleo agnóstico (`pydantic`-only) de contratos (`DomainError`, `ErrorCategory`, `Page`, `PaginationMeta`, `PagedResponse`, `ErrorResponse`, `HealthResponse`, `VersionResponse`), parsers tolerantes, redacción de secretos y renderers Markdown seguros, compartido por `npc-lib-fastapi-kit` y `npc-lib-fastmcp-kit`. |
| **Kit de Servidor FastMCP** | `npc-lib-fastmcp-kit` | Contraparte de `npc-lib-fastapi-kit` para servidores `FastMCP` (`mcp`): factory/runner (`stdio`/`streamable-http`/`sse`), `BaseMcpSettings` parametrizable, rutas `/health`/`/ready`/`/version`, logging `stderr`, `traceparent` y manejo seguro de errores de tools. |
| **Primitivas de Seguridad de Borde** | `edge-security` (`npc_lib_fastapi_kit`) | Conjunto de guardas reutilizables para servicios y BFFs FastAPI (`RateLimitPolicy`/`InMemoryRateLimitStore`, `extract_client_ip` con `trusted_proxies` derecha-a-izquierda, CSRF `Origin`/`Referer`, cookies `HttpOnly` simétricas y validadores *fail-fast* de producción). |
| **Extra Opcional `[auth]`** | `npc-lib-fastapi-kit[auth]` | Dependencia opcional (`argon2-cffi>=23.1.0`) cargada de forma perezosa únicamente al instanciar `Argon2idPasswordVerifier` (ruta *dummy* constante, invocable vía `asyncio.to_thread`), dejando las utilidades *pure-stdlib* utilizables sin `argon2-cffi`. |
| **Evento de Auditoría Zero-PII** | `build_auth_audit_event` | Diccionario plano serializable en JSON con timestamp UTC `"Z"`, redacción vía `redact_secrets`, lista blanca *fail-closed* (`DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS`, `session_id` solo como ID opaco) y descarte insensible a mayúsculas de `FORBIDDEN_AUDIT_FIELDS`. |
