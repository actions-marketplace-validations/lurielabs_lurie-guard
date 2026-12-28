# Changelog

English | [Português](CHANGELOG.pt-BR.md)

All notable changes to this project are recorded here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/). The version lives in `package.json`; the moving tag `v0` points at the latest 0.x release, the one the README examples use (`lurielabs/lurie-guard@v0`).

- **MAJOR:** a rule changes its position, a default changes, or an input or output changes incompatibly.
- **MINOR:** a new rule, framework, input or output.
- **PATCH:** fixes, re-verified facts, documentation.

`Measured` lists numbers that changed, before → after, with a link to the evidence.

## [Unreleased]

### Added
- `CHANGELOG.md` and `CHANGELOG.pt-BR.md`.

### Changed
- README: Marketplace listing, v0 status and `@v0` in the examples; ADR 0005 stays accepted.

### Fixed
- `scripts/test-fixtures.sh`: test databases are removed with their data volume (`docker rm -f -v`) and carry the labels `lurie.test=1` and `lurie.owner=<host>:<pid>`; the next run removes a killed run's databases, and a database that never became ready is removed at once.
- PG003 cost test: covers the goose fixture (`users.display_name`), which the test did not have since that fixture was added, so `test-fixtures.sh` failed.
- `scripts/validate.sh` says `node_modules` is missing instead of reporting a stale rules index.

## [0.1.1] — 2026-10-19

### Fixed
- `action.yml` description under the Marketplace's 125-character limit.

## [0.1.0] — 2026-10-19

First release (MVP).

### Added
- 21 PostgreSQL rules (PG001–PG021), each with `bad` and `good` fixtures and an evidence link into db-skills at a pinned commit; the `error` rules have a cost test that runs on PostgreSQL 15 and 18.
- Parser: PostgreSQL's own (`libpg_query` 18, WebAssembly), statements positioned in the host file.
- Frameworks and transaction wrappers: Flyway, Liquibase, Rails, Django, Alembic, dbmate, Prisma, Sqitch, goose (rollback sections off by default, ADR 0013); plain-SQL globs at any depth (ADR 0012).
- Outputs: one review per run with suggested changes, SARIF 2.1.0 (upload opt-in, ADR 0011), job summary, annotations, exit code. Report-only by default (ADR 0007).
- Optional explainer with your own key (ADR 0003); a CLI for folder and history scans.
- Scripts: `validate.sh`, `test-rules.sh`, `test-fixtures.sh`, `check-freshness.sh`; CI pinned by SHA.

[Unreleased]: https://github.com/lurielabs/lurie-guard/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/lurielabs/lurie-guard/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/lurielabs/lurie-guard/releases/tag/v0.1.0
