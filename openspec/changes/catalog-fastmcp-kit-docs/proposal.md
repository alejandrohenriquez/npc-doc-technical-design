# Proposal: Catalog & Decision Matrix for `npc-lib-fastmcp-kit` (`NPC-8.3`)

## Why
With `npc-lib-fastmcp-kit` (`v0.1.0`) published and `npc-lib-output-kit` (`v0.2.0`) deprecating its `[fastmcp]` extra, `npc-doc-technical-design` must reflect all 8 shared `npc-lib-*` libraries, the updated `FastAPI` vs `FastMCP` vs `Worker/CLI` decision matrix, the Mermaid dependency graph, migration guidance from `npc-lib-output-kit[fastmcp]`, and `llms.txt` (`[Q2]`, `[D1]`, `[D2]`).

## What Changes
- Update `llms.txt` with `fastmcp-kit` column in the Decision Matrix, pinned tags (`npc-lib-fastmcp-kit` `v0.1.0`, `npc-lib-output-kit` `v0.2.0`), new `### npc-lib-fastmcp-kit` section, and deprecation note in `### npc-lib-output-kit`.
- Update `README.md`, `doc/README.md`, `doc/GLOSSARY.md`, `doc/01_architecture/README.md`, and `doc/01_architecture/LIBS_SCOPE.md` to reflect 8 libraries, section `4.8 npc-lib-fastmcp-kit`, updated section `4.7 npc-lib-output-kit`, Mermaid graph, and responsibility matrix.

## Branch & SemVer Impact
- **Story**: `NPC-8`
- **Gitflow branch**: `feature/NPC-8.3-catalog-fastmcp-kit-docs` (from `develop`)
- **Expected SemVer impact (`[Q5]`)**: `MINOR` — promoted via `release/v0.5.0`.

## Principles Applied
`[D1]`, `[D2]`, `[A2]`, `[A3]`, `[A5]`, `[S1]`, `[S4]`, `[S7]`, `[Q1]`, `[Q2]`, `[Q3]`, `[Q4]`, `[Q5]`, `[Q6]`

## Capabilities

### New Capabilities
- `fastmcp-kit-catalog-docs`: Catalog, decision matrix, migration guide, and `llms.txt` reference for `npc-lib-fastmcp-kit` and the deprecation of `npc-lib-output-kit[fastmcp]`.
