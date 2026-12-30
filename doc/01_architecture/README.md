# Arquitectura — NP Common (`NPC`)

Este directorio agrupa el diseño arquitectónico, convenciones de nomenclatura (`npc-<capa>-<dominio>`), mapa de microservicios y ADRs del proyecto **NPC**.

## Arquitectura Limpia (*Clean Architecture*) y SOLID (`[A5]`)

- **Regla de dependencia hacia adentro**: transporte HTTP, UI y adaptadores de infraestructura dependen de casos de uso y dominio; el dominio nunca depende de frameworks ni drivers concretos.
- **SOLID pragmático**: `SRP`, `OCP`, `LSP`, `ISP` y `DIP` aplicados en equilibrio con `[A3]` (sin interfaces de implementación única ni capas pasamano especulativas).

## Resiliencia, Seguridad de Borde y Supply Chain (`[A6]`, `[S6]`, `[S7]`, `[Q7]`)

- **Resiliencia y concurrencia (`[A6]`)**: timeouts explícitos, reintentos acotados idempotentes, cero transacciones de BD abiertas durante llamadas HTTP externas, y bloqueo optimista/`SELECT ... FOR UPDATE` en transiciones críticas.
- **Borde y PII (`[S6]`)**: cero PII en logs/errores, *rate limiting* y límites de payload en endpoints públicos/auth, y validación anti-SSRF en URLs salientes.
- **Contenedores y dependencias (`[S7]`, `[Q7]`)**: `Dockerfile` *multi-stage* **no-root**, `.dockerignore`, lockfiles en CI sin `:latest` en producción, auditoría de vulnerabilidades antes de `release/vX.Y.Z`, no-regresión OpenAPI y accesibilidad base **WCAG AA**.

> Toda decisión arquitectónica documentada aquí debe respetar los principios innegociables de [`npc-doc-constitution`](../../../npc-doc-constitution/CONSTITUTION.md).
