# Proposal: Catalog & Decision Matrix for `npc-lib-output-kit` (`NPC-7.3`)

## Why
With `npc-lib-output-kit` (`v0.1.0`) published and `npc-lib-fastapi-kit` adopting its core contracts (`NPC-7.2`), the living technical design and AI reference (`npc-doc-technical-design`) must reflect the 7-library catalog, the `FastAPI` vs `FastMCP` vs `Worker/CLI` decision matrix, the optional `[fastmcp]` extra, and consumer `[tool.uv.sources]` guidance (`[Q2]`, `[D1]`, `[D2]`).

## What Changes
- Update `llms.txt` with `output-kit` in the Decision Matrix (including a `FastMCP server (stdio / streamable-http)` row), pinned tag `v0.1.0` in `[tool.uv.sources]`, API/gotchas for `npc-lib-output-kit` (core + `[fastmcp]`), and the shared-contract note under `npc-lib-fastapi-kit`.
- Update `README.md`, `doc/README.md`, `doc/GLOSSARY.md`, `doc/01_architecture/README.md`, and `doc/01_architecture/LIBS_SCOPE.md` to document the 7 `npc-lib-*` libraries, Mermaid dependency graph (`fastapi-kit --> output-kit`, `output-kit[fastmcp] -.-> observability`), section `4.7 npc-lib-output-kit`, and updated section `4.2` / responsibility matrix.
- Enforce the living-doc rule ("Estado vigente, sin changelog acumulativo") and verify 100% valid relative Markdown links.

## Branch & SemVer Impact
- **Story**: `NPC-7`
- **Gitflow branch**: `feature/NPC-7.3-npc-doc-technical-design-npc-7-3` (from `develop`)
- **Expected SemVer impact (`[Q5]`)**: `MINOR` (no version bump on `feature/*`; promoted via `release/v0.4.0`).

## Principles Applied
`[D1]`, `[D2]`, `[A2]`, `[A3]`, `[A5]`, `[S1]`, `[S4]`, `[S7]`, `[Q1]`, `[Q2]`, `[Q3]`, `[Q4]`, `[Q5]`, `[Q6]`

## Capabilities

### New Capabilities
- `output-kit-catalog-docs`: Living catalog, decision matrix, adoption guidance, and `llms.txt` reference for `npc-lib-output-kit` and `[fastmcp]`.

## Impact
- **Depends on**: `NPC-7.1` (`ARCHIVED`) and `NPC-7.2` (`ARCHIVED`).
- **Scope**: Documentation only (`npc-doc-technical-design`).
