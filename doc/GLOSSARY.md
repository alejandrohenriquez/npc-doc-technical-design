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
