# Design: 8-Library Migration Guide & ADR-001

## Decisions
- Preserve exact filename `doc/01_architecture/PHASE1_MIGRATION_GUIDE.md` so all external/internal links remain valid.
- Record `ADR-001` at `doc/01_architecture/ADR_001_AEAD_SECRET_ENCRYPTION.md` documenting: context (`NPF` and `OPENDATA` local implementations), accepted decision (defer per `[A3]`), alternatives rejected (`npc-lib-crypto-kit`, `[crypto]` extra), objective re-evaluation triggers (3rd independent consumer project or shared compliance/rotation requirement), and mandatory security invariants for local implementations (`MultiFernet` rotation, env-only keys, zero `.env`, `hide_input_in_errors=True`, zero plaintext in logs/errors, `uv audit`).
- Update all catalog tables, `[tool.uv.sources]` snippets, Mermaid labels, and cross-references to exact published tags (`observability v0.3.0`, `output-kit v0.2.0`, `fastapi-kit v2.1.0`, `fastmcp-kit v0.1.0`, `web-client v0.7.0`, `persistence v0.3.2`, `messaging v0.1.1`, `model-client v0.2.1`).
