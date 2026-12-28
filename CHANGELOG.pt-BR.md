# Changelog

[English](CHANGELOG.md) | Português

Todas as mudanças relevantes deste projeto ficam registradas aqui. O formato segue o [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), e o projeto usa [Versionamento Semântico](https://semver.org/lang/pt-BR/). A versão fica no `package.json`; a tag móvel `v0` aponta para o release 0.x mais recente, o que os exemplos do README usam (`lurielabs/lurie-guard@v0`).

- **MAJOR:** uma regra muda de posição, um padrão muda, ou uma entrada ou saída muda de forma incompatível.
- **MINOR:** uma regra, framework, entrada ou saída nova.
- **PATCH:** correções, fatos reverificados, documentação.

`Measured` lista os números que mudaram, antes → depois, com o link para a evidência.

## [Unreleased]

### Added
- `CHANGELOG.md` e `CHANGELOG.pt-BR.md`.

### Changed
- README: listagem no Marketplace, status v0 e `@v0` nos exemplos; o ADR 0005 continua aceito.

### Fixed
- `scripts/test-fixtures.sh`: os bancos de teste são removidos com o volume de dados (`docker rm -f -v`) e levam as etiquetas `lurie.test=1` e `lurie.owner=<host>:<pid>`; a execução seguinte remove os bancos de uma execução interrompida, e um banco que não ficou pronto é removido na hora.
- Teste de custo da PG003: cobre a fixture do goose (`users.display_name`), que o teste não tinha desde que a fixture entrou, e por isso o `test-fixtures.sh` falhava.
- O `scripts/validate.sh` avisa que falta o `node_modules` em vez de dizer que o índice de regras está desatualizado.

## [0.1.1] — 2026-10-19

### Fixed
- Descrição do `action.yml` abaixo do limite de 125 caracteres do Marketplace.

## [0.1.0] — 2026-10-19

Primeiro release (MVP).

### Added
- 21 regras de PostgreSQL (PG001–PG021), cada uma com fixtures `bad` e `good` e link de evidência para o db-skills num commit fixado; as regras `error` têm um teste de custo que roda no PostgreSQL 15 e 18.
- Parser: o do próprio PostgreSQL (`libpg_query` 18, WebAssembly), com os statements posicionados no arquivo de origem.
- Frameworks e wrappers de transação: Flyway, Liquibase, Rails, Django, Alembic, dbmate, Prisma, Sqitch, goose (seções de rollback desligadas por padrão, ADR 0013); globs de SQL puro em qualquer profundidade (ADR 0012).
- Saídas: uma review por execução com sugestões de mudança, SARIF 2.1.0 (upload opcional, ADR 0011), resumo do job, anotações, código de saída. Só reporta por padrão (ADR 0007).
- Explicador opcional com a sua própria chave (ADR 0003); uma CLI para varrer pastas e histórico.
- Scripts: `validate.sh`, `test-rules.sh`, `test-fixtures.sh`, `check-freshness.sh`; CI fixado por SHA.

[Unreleased]: https://github.com/lurielabs/lurie-guard/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/lurielabs/lurie-guard/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/lurielabs/lurie-guard/releases/tag/v0.1.0
