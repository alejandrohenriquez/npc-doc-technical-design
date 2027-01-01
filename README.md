# npc-doc-technical-design

Repositorio central de **Diseño Técnico, Requerimientos y Arquitectura** del proyecto **NP Common (`NPC`)**.

> **Versión documental**: `0.7.0` (`2027-01-01`, SemVer 2.0.0 — `[Q5]`) · **Constitución vigente**: `CONSTITUTION.md` `v2.0.0`
> **Constitución del Proyecto:** los principios globales innegociables y prohibiciones residen en [`npc-doc-constitution`](../npc-doc-constitution/CONSTITUTION.md).

## Descripción

Librerías técnicas Python compartidas y agnósticas transversales para todos los proyectos de NP Factory.

## Estructura

- [`llms.txt`](./llms.txt): Índice compacto orientado a modelos de IA / Gemini (matriz de decisión, tags `[tool.uv.sources]`, snippets Docker/CI, API y *gotchas* de las 8 `npc-lib-*`).
- [`doc/README.md`](./doc/README.md): Índice general de documentación técnica y funcional.
- [`doc/GLOSSARY.md`](./doc/GLOSSARY.md): Lenguaje ubicuo y glosario de dominio.
- [`doc/01_architecture/README.md`](./doc/01_architecture/README.md): Decisiones de arquitectura, bounded contexts y contratos.
- [`doc/01_architecture/LIBS_SCOPE.md`](./doc/01_architecture/LIBS_SCOPE.md): Especificación detallada de alcance (*In-Scope*, *Out-of-Scope*, contratos públicos y mejoras `P0`+`P1`) para las 8 `npc-lib-*` (Fase 1 + Fase 2).
- [`doc/01_architecture/LIBS_CROSS_PROJECT_OPPORTUNITIES.md`](./doc/01_architecture/LIBS_CROSS_PROJECT_OPPORTUNITIES.md): Contraste cross-proyecto (`np-factory`, `opendata`, `proyecto-12nt`) y oportunidades priorizadas de mejora para las 4 `npc-lib-*`.
- [`doc/01_architecture/PHASE1_MIGRATION_GUIDE.md`](./doc/01_architecture/PHASE1_MIGRATION_GUIDE.md): Catálogo de versiones publicadas Fase 1 (`v0.2.0`, `v2.0.0`, `v0.5.0`, `v0.3.0`), guía de migración desde `p12nt-lib-*` y criterios de retiro gradual.
- [`doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`](./doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md): Referencia técnica 1:1 de los 42 símbolos de `npc-lib-fastapi-kit`, primitivas de seguridad de borde, extra opcional `[auth]` y matriz de adopción.
- [`openspec/`](./openspec/): Cambios controlados de documentación técnica mediante OpenSpec.
