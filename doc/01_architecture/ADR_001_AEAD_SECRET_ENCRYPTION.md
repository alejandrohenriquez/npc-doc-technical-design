# ADR-001: Diferimiento de librería/extra compartida para cifrado simétrico AEAD (`MultiFernet`)

- **Estado**: Aceptado
- **Fecha**: `2026-12-30`
- **Historia / Change**: `NPC-9` / `NPC-9.3` (`update-migration-guide-and-aead-adr`)
- **Constitución aplicable**: [`npc-doc-constitution/CONSTITUTION.md`](../../../npc-doc-constitution/CONSTITUTION.md) `v2.0.0` (`[A3]`, `[D1]`, `[S1]`, `[S7]`)
- **Referencia de análisis**: [`LIBS_CROSS_PROJECT_OPPORTUNITIES.md`](./LIBS_CROSS_PROJECT_OPPORTUNITIES.md) (§4.1)

---

## 1. Contexto

Durante el contraste empírico entre proyectos consumidores (`NPF`, `OPENDATA`, `P12NT`) se identificaron **3 implementaciones locales** de cifrado simétrico AEAD basado en `cryptography.fernet.MultiFernet` con soporte de rotación de llaves y enmascarado de secretos en reposo:

- `np-factory/npf-svc-core-manager` (`app/settings_crypto.py`)
- `opendata/opendata-bff-monitor` (`secret_cipher.py`)
- `opendata/opendata-svc-chilecompra-ingestor` (`infrastructure/secret_cipher.py`)

El código compartido involucra una superficie muy reducida (~80–120 LOC por repositorio), pero requiere incorporar la dependencia externa nativa `cryptography` (con cadena de compilación/ruedas binarias y mayor superficie de auditoría CVE en `uv audit`).

---

## 2. Decisión

Se **difiere** la creación de una librería compartida `npc-lib-crypto-kit` y la incorporación de un extra opcional `[crypto]` en las librerías `npc-lib-*` existentes hasta que se confirme un **tercer proyecto consumidor independiente** (más allá de `NPF` y `OPENDATA`).

Mientras tanto:
1. Ninguna de las 8 librerías `npc-lib-*` publicadas declara dependencia sobre `cryptography`.
2. `NPF` y `OPENDATA` mantienen sus módulos locales de cifrado AEAD bajo sus propios ciclos de `uv audit` y rotación de llaves.

---

## 3. Alternativas Evaluadas

| Alternativa | Ventajas | Desventajas | Resultado |
| :--- | :--- | :--- | :---: |
| **A. Diferir hasta confirmar 3er proyecto consumidor** | Cumple `[A3]` (*pragmatismo y simplicidad*), cero nuevas dependencias transitivas/binarias en `npc-lib-*`, sin un 9no repo por mantener. | Duplicación controlada en 2 proyectos (`NPF`, `OPENDATA`). | **Aceptada** |
| **B. Crear `npc-lib-crypto-kit`** | Aísla `cryptography` en un paquete dedicado. | Overhead operativo de repositorio, CI, SemVer y mantenimiento para ~100 LOC usadas solo en 2 proyectos. | Rechazada (por ahora) |
| **C. Agregar extra opcional `[crypto]` en una `npc-lib-*` existente** | Evita crear un repositorio nuevo. | Rompe cohesión (`SRP` `[A5]`): ni `web-client`, ni `observability`, ni `persistence` ni `output-kit` pertenecen al dominio de cifrado de secretos en reposo. | Rechazada |

---

## 4. Criterios Objetivos de Re-evaluación

Este ADR se reabrirá únicamente si se cumple al menos una de las siguientes condiciones:
1. Un **tercer proyecto consumidor independiente** (p. ej. `P12NT` u otro proyecto nuevo) requiere cifrado simétrico AEAD de secretos en reposo con rotación de llaves.
2. Surge un requisito regulatorio o de auditoría transversal que exija un único módulo centralizado de gestión de llaves/rotación/envelope encryption entre múltiples proyectos.

---

## 5. Invariantes Obligatorios para Implementaciones Locales

Toda implementación local de cifrado AEAD en proyectos consumidores debe cumplir:
- Usar `MultiFernet` con soporte de rotación (primera llave cifra, todas descifran).
- Recibir las llaves exclusivamente desde variables de entorno del proceso o gestor de secretos (**cero lectura implícita de `.env`**, `[S1]`).
- Configurar `hide_input_in_errors=True` en modelos `pydantic-settings` que contengan llaves o secretos.
- Nunca emitir texto plano, tokens descifrados ni llaves en logs, trazas ni respuestas HTTP (`[S6]`).
- Mantener `cryptography` fijada en lockfile (`uv.lock`) y auditada con `uv audit` antes de cada release (`[S7]`).

---

## 6. Consecuencias

- **Positivas**: el grafo de dependencias de `npc-lib-*` permanece liviano (`pydantic`/stdlib/`aiohttp`/`sqlalchemy`), con tiempos de instalación/CI acotados y sin exposición innecesaria a actualizaciones nativas de `cryptography`.
- **Negativas**: `NPF` y `OPENDATA` mantienen temporalmente sus copias locales bajo las reglas de la sección 5.
