# output-kit-catalog-docs Specification

## Purpose

TBD - created by archiving change npc-doc-technical-design-npc-7-3. Update Purpose after archive.

## Requirements

### Requirement: Decision Matrix and AI Reference (`llms.txt`)
`llms.txt` SHALL include an `output-kit` column and a `FastMCP server (stdio / streamable-http)` row in the Decision Matrix, pin `npc-lib-output-kit` at tag `v0.1.0` in `[tool.uv.sources]`, document the exact 17 core and 5 `[fastmcp]` symbols plus top gotchas, and note that `npc-lib-fastapi-kit` re-exports the 8 canonical contracts from `npc-lib-output-kit`.

#### Scenario: AI consumer looks up FastMCP vs FastAPI adoption
- **WHEN** an engineer or AI agent reads `llms.txt`
- **THEN** it finds the archetype decision row for `FastMCP`, the `v0.1.0` SSH tag snippet, the core vs `[fastmcp]` API surface, and the `[tool.uv.sources]` requirement for `npc-lib-fastapi-kit` consumers

### Requirement: Architecture Catalog, Scope, and Glossary Alignment
`README.md`, `doc/README.md`, `doc/GLOSSARY.md`, `doc/01_architecture/README.md`, and `doc/01_architecture/LIBS_SCOPE.md` SHALL reflect all 7 `npc-lib-*` libraries, include `npc-lib-output-kit` (`v0.1.0`, extra `[fastmcp]`) in the repository catalog and Mermaid dependency graph, describe section `4.7 npc-lib-output-kit`, and follow "Estado vigente, sin changelog acumulativo".

#### Scenario: Navigating technical design for `npc-lib-output-kit`
- **WHEN** a reader consults `doc/README.md` and `doc/01_architecture/LIBS_SCOPE.md`
- **THEN** `npc-lib-output-kit` appears with its published tag `v0.1.0`, optional `[fastmcp]` extra, core contract ownership, and dependency relationship from `npc-lib-fastapi-kit`

### Requirement: Relative Markdown Link Integrity
Every relative Markdown link in `npc-doc-technical-design` SHALL resolve to an existing file on disk and introduce no consumer-specific prefix coupling.

#### Scenario: Link validation check
- **WHEN** all Markdown files in `npc-doc-technical-design` are checked for relative links
- **THEN** 100% of relative links resolve to existing files on disk
