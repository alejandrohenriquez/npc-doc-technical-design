# Documentación Técnica — NP Common (`NPC`)

> **Versión documental**: `0.1.0` (`2026-12-30`, SemVer 2.0.0 pre-`1.0.0` conforme a `[Q5]`) · **Constitución vigente**: `CONSTITUTION.md` `v1.0.0`

Índice maestro de documentación de negocio, arquitectura y diseño técnico del proyecto **NPC**.

## Documentos Base

1. **Constitución del Proyecto**: [`npc-doc-constitution/CONSTITUTION.md`](../../npc-doc-constitution/CONSTITUTION.md)
2. **Glosario de Dominio**: [`GLOSSARY.md`](./GLOSSARY.md)
3. **Arquitectura y Convenciones**: [`01_architecture/README.md`](./01_architecture/README.md)

## UI / Stitch

**N/A — NP Common (`NPC`) no posee repositorios `web`/UI.** El proyecto aloja exclusivamente librerías técnicas compartidas (`lib`), plantillas Copier delgadas (`template`) y documentación (`doc`). Si en el futuro se incorporara un repositorio visual, deberá registrarse su `stitch_project_id` conforme a `[A4]`.

## Catálogo de Repositorios y Alcance

Cuenta GitHub canónica: `https://github.com/alejandrohenriquez/npc-*` · Compatibilidad Python: **`>=3.12`**.

### Fase 1 (activa)

| Repositorio | Capa | Historia | Origen / Rol |
| :--- | :---: | :---: | :--- |
| `npc-doc-constitution` | `doc` | — | Constitución vigente (`v1.0.0`) y enmiendas OpenSpec. |
| `npc-doc-technical-design` | `doc` | — | Diseño técnico, glosario, catálogo y guía de migración. |
| `npc-template-lib` | `template` | `NPC-1` | Plantilla Copier delgada para librerías Python (`uv_build`, `py.typed`, pytest ≥90% cov, sin `python-semantic-release`). |
| `npc-lib-observability` | `lib` | `NPC-2` | W3C `traceparent` ASGI y logging estructurado JSON (migrada de `p12nt-lib-observability`). |
| `npc-lib-fastapi-kit` | `lib` | `NPC-3` | Factory `FastAPI`, errores RFC 9110, paginación, health y base settings parametrizable (absorbe `p12nt-lib-settings`). |
| `npc-lib-web-client` | `lib` | `NPC-4` | Cliente HTTP declarativo YAML (`web_client.yaml`) con `env_prefix` configurable (migrada de `p12nt-lib-web-client`). |
| `npc-lib-persistence` | `lib` | `NPC-5` | SQLModel + `asyncpg` + CLI `init-db` sin DDL en *lifespan* (migrada de `p12nt-lib-persistence`). |
| `npc-template-svc` | `template` | `NPC-6` | Plantilla Copier delgada para microservicios FastAPI (`Dockerfile` multi-stage no-root, flags opt-in `npc-lib-*`). |

### Fase 2 (diferida)

| Repositorio | Capa | Condición de entrada |
| :--- | :---: | :--- |
| `npc-lib-messaging` | `lib` | Validar `p12nt-lib-messaging` con al menos 1 consumidor productivo real en `P12NT` antes de congelar la API transversal. |
| `npc-lib-model-client` | `lib` | Incorporar bajo demanda cuando un segundo proyecto requiera estandarizar LangChain multi-proveedor. |

### Exclusiones explícitas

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
