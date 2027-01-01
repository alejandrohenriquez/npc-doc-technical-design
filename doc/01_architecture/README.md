# Arquitectura — NP Common (`NPC`)

Este directorio agrupa el diseño arquitectónico, convenciones de nomenclatura (`npc-<capa>-<dominio>`), mapa de microservicios y ADRs del proyecto **NPC**.

## Arquitectura Limpia (*Clean Architecture*) y SOLID (`[A5]`)

- **Regla de dependencia hacia adentro**: transporte HTTP, UI y adaptadores de infraestructura dependen de casos de uso y dominio; el dominio nunca depende de frameworks ni drivers concretos.
- **SOLID pragmático**: `SRP`, `OCP`, `LSP`, `ISP` y `DIP` aplicados en equilibrio con `[A3]` (sin interfaces de implementación única ni capas pasamano especulativas).

## Resiliencia, Seguridad de Borde y Supply Chain (`[A6]`, `[S6]`, `[S7]`, `[Q7]`)

- **Resiliencia y concurrencia (`[A6]`)**: timeouts explícitos, reintentos acotados idempotentes, cero transacciones de BD abiertas durante llamadas HTTP externas, y bloqueo optimista/`SELECT ... FOR UPDATE` en transiciones críticas.
- **Borde y PII (`[S6]`)**: cero PII en logs/errores, *rate limiting* y límites de payload en endpoints públicos/auth, y validación anti-SSRF en URLs salientes.
- **Contenedores y dependencias (`[S7]`, `[Q7]`)**: `Dockerfile` *multi-stage* **no-root**, `.dockerignore`, lockfiles en CI sin `:latest` en producción, auditoría de vulnerabilidades antes de `release/vX.Y.Z`, no-regresión OpenAPI y accesibilidad base **WCAG AA**.

## Convenciones Técnicas de Plataforma (`NPC`)

- **Cuenta GitHub canónica**: `https://github.com/alejandrohenriquez/npc-*` (sin dependencias hacia `proyecto-12n` ni hacia librerías privadas de proyectos de negocio).
- **Compatibilidad Python**: `requires-python = ">=3.12"` en todas las librerías `npc-lib-*` (`[A3]`).
- **Empaquetado y calidad de librerías**: `uv_build`, `py.typed`, `__all__` explícito en raíz de paquete, lockfile `uv.lock` verificado (`uv lock --check`) y cobertura mínima **`pytest` ≥90%**.
- **Configuración segura (`[S1]`)**: ninguna librería `npc-lib-*` lee archivos `.env` implícitamente ni hardcodea prefijos de proyecto (`P12NT_`, `OPENDATA_`, `NPF_`). Toda configuración se inyecta con argumentos explícitos o `env_prefix` configurable.
- **Exclusión de plantillas Copier (`[A7]`)**: `NPC` no mantiene `npc-template-*`. La gobernanza normativa reside en `<prefix>-doc-constitution` + `npf-project-bootstrap`, el código reutilizable en `npc-lib-*` y los workflows CI/tagging compatibles con `npf-release-promote` (sin `python-semantic-release`) en GitHub Reusable Workflows o referencias técnicas.
- **Estrategia de migración gradual desde `p12nt-lib-*`** (detalle completo en [`PHASE1_MIGRATION_GUIDE.md`](./PHASE1_MIGRATION_GUIDE.md)):
  1. Estabilizar las librerías `npc-lib-*` con paridad funcional, `Python >=3.12` y cobertura `pytest` ≥90% en `NPC` (Fase 1 — completado en `NPC-2`..`NPC-5`).
  2. Promover versiones iniciales a `main` con `.github/workflows/semver.yml` idempotente sin `python-semantic-release`: `npc-lib-observability` `v0.2.0`, `npc-lib-fastapi-kit` `v2.0.0`, `npc-lib-web-client` `v0.5.0` y `npc-lib-persistence` `v0.3.0`.
  3. Migrar progresivamente consumidores en `P12NT` (y adoptar en `OPENDATA` u otros repositorios consumidores) fijando tags SemVer inmutables vía SSH (`[D2]`, `[S7]`).
  4. Retirar cada `p12nt-lib-*` solo cuando cuente con cero consumidores activos verificados.

## Documentos de Arquitectura

- [`../../llms.txt`](../../llms.txt): Referencia compacta IA / Gemini de las 8 librerías `npc-lib-*` (matriz de decisión, tags `[tool.uv.sources]`, snippets Docker/CI y *gotchas*).
- [`LIBS_SCOPE.md`](./LIBS_SCOPE.md): Especificación normativa de alcance (*In-Scope*, *Out-of-Scope*, API pública y contratos `P0`+`P1`) de las 8 librerías (`npc-lib-*`, Fase 1 + Fase 2) y exclusión formal de plantillas Copier.
- [`LIBS_CROSS_PROJECT_OPPORTUNITIES.md`](./LIBS_CROSS_PROJECT_OPPORTUNITIES.md): Contraste empírico de las 4 `npc-lib-*` frente a `np-factory`, `opendata` y `proyecto-12nt` con oportunidades priorizadas (`P0`/`P1`/`P2`).
- [`PHASE1_MIGRATION_GUIDE.md`](./PHASE1_MIGRATION_GUIDE.md): Catálogo publicado de las 8 librerías `npc-lib-*` (`v0.3.0`, `v0.2.0`, `v2.1.0`, `v0.1.0`, `v0.7.0`, `v0.3.2`, `v0.1.1`, `v0.2.1`), guía práctica de migración y plan de retiro gradual.
- [`EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`](./EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md): Guía de adopción de seguridad de borde (`NPC-11.1`), extra opcional `[auth]` (`NPC-12.1`), firmas 1:1 de los 42 símbolos de `npc-lib-fastapi-kit` y matriz por consumidor.
- [`ADR_001_AEAD_SECRET_ENCRYPTION.md`](./ADR_001_AEAD_SECRET_ENCRYPTION.md): ADR-001 que difiere una librería/extra compartida para cifrado simétrico AEAD (`MultiFernet`) hasta confirmar un tercer proyecto consumidor (`[A3]`).

> Toda decisión arquitectónica documentada aquí debe respetar los principios innegociables de [`npc-doc-constitution`](../../../npc-doc-constitution/CONSTITUTION.md).
