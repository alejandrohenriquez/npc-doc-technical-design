# phase1-catalog-and-migration-guide Specification

## Purpose

TBD - created by archiving change phase1-catalog-and-migration-guide-docs. Update Purpose after archive.

## Requirements

### Requirement: Catálogo publicado de librerías Fase 1
El repositorio `npc-doc-technical-design` SHALL mantener un catálogo actualizado con las versiones promovidas en `main` de las 4 librerías compartidas de Fase 1 (`npc-lib-observability`, `npc-lib-fastapi-kit`, `npc-lib-web-client`, `npc-lib-persistence`), su cuenta remota canónica `github.com/alejandrohenriquez/npc-lib-*`, su compatibilidad `Python >=3.12` y su modelo de release CI sin `python-semantic-release` (`[A2]`, `[A3]`, `[A7]`, `[Q5]`).

#### Scenario: Consulta de versiones publicadas e instalación determinista vía uv
- **WHEN** un equipo consumidor consulta `doc/README.md` y `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md`
- **THEN** encuentra las versiones publicadas (`v0.2.0`, `v2.0.0`, `v0.5.0`, `v0.3.0`), sus commits promovidos en `main` y la configuración `[tool.uv.sources]` por tag inmutable sobre SSH
- **AND** no aparece ninguna plantilla Copier (`npc-template-*`) como entregable activo (`[A7]`).

### Requirement: Guía de migración desde `p12nt-lib-*` y criterios de retiro gradual
El diseño técnico SHALL documentar en `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` el mapeo de imports, los cambios incompatibles (*breaking*), los ejemplos de configuración agnóstica (`env_prefix`, cero `.env` implícito `[S1]`) y el criterio de retiro gradual de `p12nt-lib-*` (incluida la absorción de `p12nt-lib-settings` en `npc-lib-fastapi-kit`, `[A3]`).

#### Scenario: Migración de un servicio consumidor desde `p12nt-lib-*`
- **WHEN** un desarrollador migra un servicio de `P12NT` (o adopta las librerías en `OPENDATA`) siguiendo `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md`
- **THEN** dispone del mapeo exacto de paquetes e imports verificados contra `__all__` de las 4 librerías, la sustitución de `p12nt-lib-settings` por `BaseServiceSettings` + `service_settings_config(env_prefix=...)`, el uso del extra opcional `npc-lib-persistence[sqlmodel]` y la política para retirar cada repositorio `p12nt-lib-*` solo cuando cuente con cero consumidores activos (`[D1]`, `[D2]`, `[S1]`).

### Requirement: Integridad de índices y enlaces relativos
Todos los índices del repositorio (`README.md`, `doc/README.md`, `doc/01_architecture/README.md`, `doc/01_architecture/LIBS_SCOPE.md`) SHALL enlazar `PHASE1_MIGRATION_GUIDE.md` y mantener el 100% de los enlaces Markdown relativos válidos.

#### Scenario: Verificación de enlaces relativos en `npc-doc-technical-design`
- **WHEN** se validan todos los archivos Markdown del repositorio
- **THEN** el 100% de los enlaces relativos resuelven a archivos existentes en disco y las cabeceras mantienen coherencia con `CONSTITUTION.md v2.0.0`.
