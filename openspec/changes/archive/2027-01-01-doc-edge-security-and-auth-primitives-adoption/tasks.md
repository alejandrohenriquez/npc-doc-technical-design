# Tasks: Edge Security & Optional `[auth]` Adoption Docs (`NPC-12.2`)

## 1. Guía de Adopción y Referencia Técnica
- [x] 1.1 Crear `doc/01_architecture/EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` con cobertura completa de `NPC-11.1` y `NPC-12.1`
  > Incluir firmas exactas 1:1 de las primitivas de Rate Limiting, `trusted_proxies`, CSRF Origin/Referer, cookies `HttpOnly`, guardas *fail-fast* de producción, extra opcional `[auth]` (`Argon2idPasswordVerifier` con `asyncio.to_thread`), `InMemoryRevokedTokenStore` y constructor Zero-PII `build_auth_audit_event` (`DEFAULT_ALLOWED_AUDIT_METADATA_FIELDS` / `FORBIDDEN_AUDIT_FIELDS`), usando ejemplos 100% agnósticos (`MYAPP_`, `https://app.example.com`).
- [x] 1.2 Documentar en `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md` la tabla SemVer `v2.1.0` → `v2.2.0` (`MINOR`), snippet `[tool.uv.sources]` inmutable (`npc-lib-fastapi-kit[auth]` + `npc-lib-output-kit`) y matriz separada de adopción para `NPF-125`/`NPF-126` (respetando `NPF [A1]`), `OPENDATA-37`/`OPENDATA-38` y `P12NT-94`.

## 2. Actualización de Catálogo, Alcance, IA y Glosario
- [x] 2.1 Actualizar `doc/01_architecture/LIBS_SCOPE.md` (§4.2 `npc-lib-fastapi-kit`)
  > Incorporar las capacidades de seguridad de borde y extra opcional `[auth]` en `In-Scope`, listar los 42 símbolos de `__all__` en `Superficie de API Pública` y refinar `Out-of-Scope` distinguiendo primitivas compartidas de lógica JWT/RBAC/Redis del consumidor.
- [x] 2.2 Actualizar `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` (§3.2)
  > Mantener `v2.1.0` en el catálogo de las 8 librerías publicadas en `main`, añadir enlace a `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`, mencionar el extra opcional `[auth]` y documentar el delta `v2.1.0` → `v2.2.0` (`MINOR`, pendiente de `release/v2.2.0`).
- [x] 2.3 Actualizar `llms.txt` en la sección `npc-lib-fastapi-kit`
  > Añadir API resumida y gotchas clave (`[auth]`, `asyncio.to_thread`, `trusted_proxies`, `httponly=True`, `session_id` opaco en auditoría Zero-PII) preservando `v2.1.0` en `[tool.uv.sources]` con nota explícita de `v2.2.0`.
- [x] 2.4 Actualizar `doc/GLOSSARY.md` con los términos `Primitivas de Seguridad de Borde`, `Extra Opcional [auth]` y `Evento de Auditoría Zero-PII`.
- [x] 2.5 Actualizar los índices `README.md`, `doc/README.md` y `doc/01_architecture/README.md` enlazando `EDGE_SECURITY_AND_AUTH_ADOPTION_GUIDE.md`
  > Conservar la versión documental `0.6.0` (sin bump en rama `feature/*` hasta `release/v0.7.0`) y aplicar la regla editorial "Estado vigente, sin changelog acumulativo".

## 3. Verificación Documental
- [x] 3.1 Verificar paridad 1:1 de los 42 símbolos de `npc_lib_fastapi_kit.__all__`, firmas exactas, enlaces Markdown relativos válidos al 100%, veracidad de versiones (`v2.1.0` en `main` / `0.6.0` en docs) y ausencia de bloques `**NPC-12.2**:` o números de línea frágiles.
