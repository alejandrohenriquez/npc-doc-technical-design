# Proposal: Catálogo Publicado Fase 1 y Guía de Migración (`npc-lib-*`)

- **Historia**: `NPC-6`
- **Change**: `NPC-6.1` (`npc-doc-technical-design`)
- **Impacto SemVer esperado (`[Q5]`)**: `MINOR` (nueva documentación contractual de catálogo publicado y guía de migración en `0.1.0` → `0.2.0` en próxima promoción `release/v0.2.0`).
- **Principios constitucionales aplicables**: `[D1]`, `[D2]`, `[A2]`, `[A3]`, `[A7]`, `[S1]`, `[Q1]`, `[Q4]`, `[Q5]`, `[Q6]`.

## Motivación

Las cuatro librerías compartidas de Fase 1 de **NP Common (`NPC`)** —`npc-lib-observability` (`v0.2.0`), `npc-lib-fastapi-kit` (`v2.0.0`), `npc-lib-web-client` (`v0.5.0`) y `npc-lib-persistence` (`v0.3.0`)— ya completaron su migración agnóstica desde `p12nt-lib-*`, alcanzaron compatibilidad `Python >=3.12`, retiraron `python-semantic-release` a favor de `.github/workflows/semver.yml` idempotente (`[A7]`), y fueron promovidas a `main` (`NPC-2`..`NPC-5` en `DONE`).

Para habilitar la adopción ordenada en proyectos consumidores (`P12NT`, `OPENDATA` y futuros repositorios) y el retiro gradual de `p12nt-lib-*` (incluida la absorción de `p12nt-lib-settings` dentro de `npc-lib-fastapi-kit`), `npc-doc-technical-design` necesita consolidar el catálogo con versiones publicadas y una guía práctica de migración sin referencias a plantillas Copier retiradas (`[A7]`).

## Alcance

### Incluido (*In-Scope*)
1. Crear `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` con:
   - Catálogo oficial de versiones publicadas de Fase 1 (`v0.2.0`, `v2.0.0`, `v0.5.0`, `v0.3.0`), SHAs en `main`, cobertura verificada, instalación vía `uv` por tag SSH (`github.com/alejandrohenriquez/npc-lib-*`) y política de CI/SemVer (`semver.yml`, sin `python-semantic-release`).
   - Mapeo exacto de migración librería por librería desde `p12nt-lib-*` (y `p12nt-lib-settings` → `npc-lib-fastapi-kit`), cubriendo imports públicos (`__all__`), cambios *breaking* (`env_prefix`, `cors_origins=None`, `OPENAPI_URL` opcional, extra `[sqlmodel]`) y checklist por consumidor.
   - Estrategia de adopción por ecosistema (`P12NT`, `OPENDATA`, `NPF`) y criterios verificables de retiro definitivo de `p12nt-lib-*`.
2. Actualizar los índices y tablas del diseño técnico (`README.md`, `doc/README.md`, `doc/01_architecture/README.md`, `doc/01_architecture/LIBS_SCOPE.md`) para reflejar las versiones publicadas de Fase 1 y enlazar `PHASE1_MIGRATION_GUIDE.md`.

### Excluido (*Out-of-Scope*)
- Reintroducción o documentación operativa de plantillas Copier (`npc-template-*`), retiradas formalmente por `CONSTITUTION.md v2.0.0` (`[A7]`).
- Modificaciones de código en los proyectos consumidores (`P12NT`, `OPENDATA`, `NPF`).
- Promoción `release/v0.2.0` de `npc-doc-technical-design` (se ejecuta aparte con `npf-release-promote` conforme a `[Q5]`/`[Q6]`).
