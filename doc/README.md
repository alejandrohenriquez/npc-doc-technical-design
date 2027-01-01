# Documentación Técnica — NP Common (`NPC`)

> **Versión documental**: `0.7.0` (`2027-01-01`, SemVer 2.0.0 pre-`1.0.0` conforme a `[Q5]`) · **Constitución vigente**: `CONSTITUTION.md` `v2.0.0`

Índice maestro de documentación de negocio, arquitectura y diseño técnico del proyecto **NPC**.

## Documentos Base

1. **Constitución del Proyecto**: [`npc-doc-constitution/CONSTITUTION.md`](../../npc-doc-constitution/CONSTITUTION.md)
2. **Índice compacto IA / Gemini (`llms.txt`)**: [`llms.txt`](../llms.txt)
3. **Glosario de Dominio**: [`GLOSSARY.md`](./GLOSSARY.md)
4. **Arquitectura y Convenciones**: [`01_architecture/README.md`](./01_architecture/README.md)
5. **Especificación de Alcance (`npc-lib-*`)**: [`01_architecture/LIBS_SCOPE.md`](./01_architecture/LIBS_SCOPE.md)
6. **Contraste Cross-Proyecto y Mejoras (`npc-lib-*`)**: [`01_architecture/LIBS_CROSS_PROJECT_OPPORTUNITIES.md`](./01_architecture/LIBS_CROSS_PROJECT_OPPORTUNITIES.md)
7. **Catálogo Publicado (8 librerías) y Guía de Migración**: [`01_architecture/PHASE1_MIGRATION_GUIDE.md`](./01_architecture/PHASE1_MIGRATION_GUIDE.md)
8. **Guía de Adopción: Seguridad de Borde y Extra `[auth]` (`npc-lib-fastapi-kit`)**: [`01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`](./01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md)
9. **ADR-001 — Diferimiento de Cifrado AEAD (`MultiFernet`)**: [`01_architecture/ADR_001_AEAD_SECRET_ENCRYPTION.md`](./01_architecture/ADR_001_AEAD_SECRET_ENCRYPTION.md)

## UI / Stitch

**N/A — NP Common (`NPC`) no posee repositorios `web`/UI.** El proyecto aloja exclusivamente librerías técnicas compartidas (`lib`) y documentación (`doc`). Si en el futuro se incorporara un repositorio visual, deberá registrarse su `stitch_project_id` conforme a `[A4]`.

## Catálogo de Repositorios y Alcance

Cuenta GitHub canónica: `https://github.com/alejandrohenriquez/npc-*` · Compatibilidad Python: **`>=3.12`**.

### Fase 1 (activa)

| Repositorio | Capa | Historia | Versión publicada (`main`) | Origen / Rol |
| :--- | :---: | :---: | :---: | :--- |
| `npc-doc-constitution` | `doc` | — | `v2.0.0` | Constitución vigente (`v2.0.0`) y enmiendas OpenSpec. |
| `npc-doc-technical-design` | `doc` | `NPC-6` / `NPC-9` / `NPC-12` (`DONE`) | **`0.7.0`** (`v0.7.0`) | Diseño técnico, `llms.txt`, glosario, catálogo, ADR-001, guía de adopción de seguridad de borde/`[auth]` y guía de migración ([`PHASE1_MIGRATION_GUIDE.md`](./01_architecture/PHASE1_MIGRATION_GUIDE.md)). |
| `npc-lib-observability` | `lib` | `NPC-2` / `NPC-9` (`DONE`) | **`0.3.0`** (`v0.3.0`) | W3C `traceparent` ASGI (`trace_id`/`span_id`), `trace_context_scope`, logging JSON Zero-PII, redacción de secretos y `safe_log_extra`. |
| `npc-lib-output-kit` | `lib` | `NPC-7` (`DONE`) | **`0.2.0`** (`v0.2.0`) | Contratos canónicos de salida (`pydantic`-only), redacción de secretos, parsers tolerantes y renderers Markdown seguros (extra `[fastmcp]` deprecado en favor de `npc-lib-fastmcp-kit`). |
| `npc-lib-fastapi-kit` | `lib` | `NPC-3` / `NPC-7` / `NPC-11` / `NPC-12` (`DONE`) | **`2.2.0`** (`v2.2.0`) | Factory `FastAPI`, errores RFC 9110 sanitizados, `BodySizeLimitMiddleware`, paginación, `/health`/`/ready`/`/version`, `BaseServiceSettings`, primitivas de seguridad de borde (*rate limiting*, CSRF, `HttpOnly`, guardas de producción) y extra opcional `[auth]` (Argon2id, revocación `jti`, auditoría Zero-PII). |
| `npc-lib-fastmcp-kit` | `lib` | `NPC-8` (`DONE`) | **`0.1.0`** (`v0.1.0`) | Factory `FastMCP`, `run_mcp_server`, `BaseMcpSettings` parametrizable (cero `.env`), `/health`/`/ready`/`/version`, `SkillsDirectoryProvider` opcional, logging `stderr`, W3C `traceparent` y manejo controlado de errores de tools MCP (re-exporta `npc-lib-output-kit`). |
| `npc-lib-web-client` | `lib` | `NPC-4` / `NPC-9` (`DONE`) | **`0.7.0`** (`v0.7.0`) | Cliente HTTP declarativo YAML (`web_client.yaml`), `headers` por llamada, `OPENAPI_URL` opcional, `data`+`meta`/`items`, `response_body`/`response_json` acotados, `FakeHttpTransport` y `validate_outbound_url` anti-SSRF (`[S6]`). |
| `npc-lib-persistence` | `lib` | `NPC-5` (`DONE`) | **`0.3.2`** (`v0.3.2`) | SQLAlchemy 2.x Async + `asyncpg` + extra opcional `[sqlmodel]`, `transaction()`, `read_only`, `ready(timeout=...)` y `async_init_db` fuera de banda (sin DDL en *lifespan*). |

### Fase 2 (publicada)

| Repositorio | Capa | Versión publicada (`main`) | Rol |
| :--- | :---: | :---: | :--- |
| `npc-lib-messaging` | `lib` | **`0.1.1`** (`v0.1.1`) | Mensajería AMQP (`aio-pika`), Outbox Relay y despacho idempotente (`exchange_name` y `attempt_header` parametrizables). |
| `npc-lib-model-client` | `lib` | **`0.2.1`** (`v0.2.1`) | Cliente LLM multi-proveedor (Google, NVIDIA, Ollama) con catálogo YAML, `env` inyectable y `FakeModelClient`. |

### Exclusiones explícitas

- **`npc-template-lib` y `npc-template-svc` (plantillas Copier)**: **descartadas (`CONSTITUTION.md v2.0.0`, `[A7]`)**. Evidencia empírica: `0/4` repos en `NPF` y `0/5` en `OPENDATA` usan Copier, mientras en `P12NT` generó deriva y fricción de mantenimiento. Sus responsabilidades quedan mejor cubiertas por `<prefix>-doc-constitution` + `npf-project-bootstrap` (gobernanza), `npc-lib-*` (código reutilizable vía `uv`) y GitHub Reusable Workflows (CI/tagging).
- **`p12nt-template-web`**: **descartada** (acoplada a JS/JSX, Lexical, temas Sepia/Neón y sin TypeScript/Tailwind/Playwright/Stitch).
- **`p12nt-lib-settings`**: **no se migra como repositorio separado** (<50 LOC); se absorbe como módulo parametrizable (`env_prefix` explícito, sin lectura implícita de `.env`) dentro de `npc-lib-fastapi-kit`.

## Arquitectura Limpia y SOLID ([A5])

Todo repositorio `npc-*` aplica **Arquitectura Limpia (*Clean Architecture*)** y los principios **SOLID** (`SRP`, `OCP`, `LSP`, `ISP`, `DIP`) conforme a `[A5]` de `npc-doc-constitution/CONSTITUTION.md`, en equilibrio con `[A3]`:

- **Regla de dependencia**: transporte HTTP, UI e infraestructura dependen de casos de uso y dominio; el dominio se mantiene libre de frameworks y drivers concretos.
- **Pragmatismo (`[A3]`)**: crear puertos/interfaces únicamente en fronteras reales (persistencia, servicios externos o políticas sustituibles), evitando abstracciones pasamano especulativas.

## Resiliencia, Seguridad de Borde y Supply Chain ([A6], [S6], [S7], [Q7])

- **`[A6]` Resiliencia y concurrencia**: timeouts explícitos, *backoff* acotado idempotente, cero TX BD abiertas durante HTTP externo y control de concurrencia (optimista o `SELECT ... FOR UPDATE`).
- **`[S6]` Borde y datos personales**: cero PII en logs/errores, *rate limiting*, límites de payload y validación anti-SSRF en URLs salientes configurables.
- **`[S7]` Contenedores y supply chain**: builds *multi-stage* con usuario **no-root**, `.dockerignore`, lockfiles deterministas en CI (`uv lock --check`, `npm ci`), sin `:latest` en producción y auditoría de vulnerabilidades/licencias antes de `release/vX.Y.Z`.
- **`[Q7]` Contratos y accesibilidad**: pruebas de no-regresión OpenAPI y accesibilidad base **WCAG AA** en vistas web.

## Versionado Semántico ([Q5])

Todo repositorio `npc-*` mantiene una versión conforme a **SemVer 2.0.0** (`MAJOR.MINOR.PATCH`; disciplina `0.MINOR.PATCH` en desarrollo inicial pre-`1.0.0`) en su fuente de verdad única por stack, según `[Q5]` de `npc-doc-constitution/CONSTITUTION.md`:

| Stack / Capa (`[A2]`) | Fuente de verdad única | Tag Git de release | Política de runtime (`/version`, `[S4]`) |
| :--- | :--- | :---: | :--- |
| Python (`svc`, `bff`, `mcp`, `wrk`, `job`, `cli`, `lib`, `lab`) | `pyproject.toml` (`[project].version`) | `vX.Y.Z` | Lectura dinámica desde metadata/paquete en `/version` (sin literales divergentes). |
| Node/TS (`web`, `cli`/`lib` TS) | `package.json` (`"version"`) | `vX.Y.Z` | Expuesto opcionalmente en build/UI; sin literal paralelo divergente. |
| `*-doc-constitution` | `CONSTITUTION.md` (encabezado de versión e historial) | `vX.Y.Z` (si usa releases/tags) | Indexado por `SHA-256` en NP Factory. |
| `*-doc-technical-design` | Metadato de versión en `README.md` y `doc/README.md` | `vX.Y.Z` (si usa releases/tags) | N/A |
| `infra` | `VERSION` o metadato en `README.md` | `vX.Y.Z` (si tiene `.git` propio) | N/A |

- **Criterios de incremento**: `MAJOR` para cambios incompatibles (*breaking*) en contratos, API, CLI, esquemas o invariantes; `MINOR` para nuevas capacidades compatibles hacia atrás; `PATCH` para correcciones compatibles, ajustes editoriales o refactors sin cambio de contrato observable.
- **Archivos secundarios y lockfiles**: mantener alineados los archivos de versión derivados (p. ej. `__init__.py`) y lockfiles (p. ej. `uv.lock`) en `release/vX.Y.Z` y `hotfix/vX.Y.Z` antes de promocionar a `main` (`[Q4]`, `[Q6]`).

## Flujo Gitflow ([Q6])

Todo repositorio Git `npc-*` opera bajo **Gitflow** conforme a `[Q6]` de `npc-doc-constitution/CONSTITUTION.md`:

- **Ramas permanentes (sin commits directos)**: `main` (producción, tags `vX.Y.Z`) y `develop` (integración diaria).
- **Ramas de trabajo**: `feature/<KEY-N.M>-<slug>` y `bugfix/<KEY-N.M>-<slug>` desde `develop` (huérfanos: `feature/<repo>-<slug>` / `bugfix/<repo>-<slug>`). Se archiva con `openspec archive` en la rama antes de integrar a `develop` con `git merge --no-ff` o Pull Request.
- **Ramas de release y hotfix**: `release/vX.Y.Z` (desde `develop`) y `hotfix/vX.Y.Z` (desde `main`) ejecutan el bump SemVer `[Q5]`, se integran a `main` (tag `vX.Y.Z`) y se reintegran (*merge back*) a `develop`.
