# Design: Catalog & Decision Matrix for `npc-lib-output-kit` (`NPC-7.3`)

## Files Updated
1. `llms.txt`: Decision Matrix (`output-kit` column + `FastMCP server (stdio / streamable-http)` row), `[tool.uv.sources]` pin (`v0.1.0`), `### npc-lib-output-kit` section (17 core + 5 `[fastmcp]` exports and gotchas), and shared-contract note under `### npc-lib-fastapi-kit`.
2. `README.md` & `doc/01_architecture/README.md`: Update count from 6 to 7 `npc-lib-*` libraries.
3. `doc/README.md`: Add `npc-lib-output-kit` (`v0.1.0`, extra `[fastmcp]`) to the catalog table and note `npc-lib-fastapi-kit` re-exporting core contracts from it.
4. `doc/01_architecture/LIBS_SCOPE.md`:
   - Update intro/count to 7 shared libraries.
   - Add `npc-lib-output-kit` row and Mermaid edges (`FastAPI --> OutputKit`, `OutputKit -. "opcional [fastmcp]" .-> Obs`).
   - Update `4.2 npc-lib-fastapi-kit` and section 5 responsibility matrix.
   - Add section `4.7 npc-lib-output-kit` (In-Scope, Out-of-Scope, `__all__`, adoption by archetype `FastAPI` vs `FastMCP` vs `Worker/CLI`, Docker/CI note).
5. `doc/GLOSSARY.md`: Add concise entry for **Contratos Canónicos de Salida** (`npc-lib-output-kit`).

## Editorial Rules
- Maintain "Estado vigente, sin changelog acumulativo" (no historical `**NPC-7.x**` blocks stacked in table cells, no fragile line numbers).
- Keep exact symbol names verified against `npc_lib_output_kit.__all__` and `npc_lib_output_kit.fastmcp.__all__`.

## Verification
- Automated Python (`py -`) script validating 100% relative Markdown link integrity and presence of all 22 exported symbols (`17` core + `5` `[fastmcp]`).
- `openspec validate "npc-doc-technical-design-npc-7-3" --strict`.
