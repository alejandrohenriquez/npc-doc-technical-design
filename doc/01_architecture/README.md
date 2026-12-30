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
- **Compatibilidad Python**: `requires-python = ">=3.12"` en todas las librerías `npc-lib-*` y plantillas `npc-template-*` (`[A3]`).
- **Empaquetado y calidad de librerías**: `uv_build`, `py.typed`, `__all__` explícito en raíz de paquete, lockfile `uv.lock` verificado (`uv lock --check`) y cobertura mínima **`pytest` ≥90%**.
- **Configuración segura (`[S1]`)**: ninguna librería `npc-lib-*` lee archivos `.env` implícitamente ni hardcodea prefijos de proyecto (`P12NT_`, `OPENDATA_`, `NPF_`). Toda configuración se inyecta con argumentos explícitos o `env_prefix` configurable.
- **CI compatible con Gitflow + `npf-release-promote` (`[Q5]`, `[Q6]`, `[A7]`)**: los workflows generados por `npc-template-*` ejecutan calidad/tests y tagging idempotente `vX.Y.Z` en `main` **sin `python-semantic-release`**, evitando doble bump SemVer.
- **Estrategia de migración gradual desde `p12nt-lib-*`**:
  1. Crear y estabilizar las librerías `npc-lib-*` con paridad funcional y tests ≥90% en `NPC` (Fase 1).
  2. Publicar tags `v0.1.0` / `v1.0.0` en `github.com/alejandrohenriquez/npc-*`.
  3. Migrar progresivamente consumidores en `P12NT` (y adoptar en nuevos proyectos como `OPENDATA` o futuros repos `NPF`) con wrappers de transición cuando corresponda (`[D2]`).
  4. Retirar `p12nt-lib-*` solo cuando todos sus consumidores hayan migrado.

> Toda decisión arquitectónica documentada aquí debe respetar los principios innegociables de [`npc-doc-constitution`](../../../npc-doc-constitution/CONSTITUTION.md).
