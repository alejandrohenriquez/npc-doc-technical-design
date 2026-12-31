# fastmcp-kit-catalog-docs Specification

## Purpose

TBD - created by archiving change catalog-fastmcp-kit-docs. Update Purpose after archive.

## Requirements

### Requirement: Decision Matrix and AI Reference (`llms.txt`)
`llms.txt` SHALL include a `fastmcp-kit` column in the Decision Matrix (`FastMCP server` → `fastmcp-kit: YES`, `output-kit: YES (core via fastmcp-kit)`), pin `npc-lib-fastmcp-kit` (`v0.1.0`) and `npc-lib-output-kit` (`v0.2.0`) in `[tool.uv.sources]`, document `npc-lib-fastmcp-kit` API/gotchas, and mark `npc-lib-output-kit[fastmcp]` as deprecated.

#### Scenario: AI consumer looks up FastMCP server stack
- **WHEN** an engineer or AI agent reads `llms.txt`
- **THEN** it selects `npc-lib-fastmcp-kit` (`v0.1.0`) with `npc-lib-output-kit` (`v0.2.0`) in `[tool.uv.sources]` and sees `[fastmcp]` marked deprecated

### Requirement: 8-Library Catalog, Architecture Scope, and Glossary
`README.md`, `doc/README.md`, `doc/GLOSSARY.md`, `doc/01_architecture/README.md`, and `doc/01_architecture/LIBS_SCOPE.md` SHALL reflect all 8 `npc-lib-*` libraries, add section `4.8 npc-lib-fastmcp-kit` with migration guidance from `npc-lib-output-kit[fastmcp]`, update the Mermaid graph, and keep 100% valid relative Markdown links.

#### Scenario: Verifying living documentation integrity
- **WHEN** all Markdown files in `npc-doc-technical-design` are validated
- **THEN** 100% of relative links resolve to existing files and all `npc-lib-fastmcp-kit` references match published tags
