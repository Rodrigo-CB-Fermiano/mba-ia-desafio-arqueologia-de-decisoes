# ADR-012: Upgrade para Laravel 10 e PHP 8.2

## Status
Accepted

## Data
2023-07-11

## Contexto
A aplicação rodava Laravel 9 / PHP 8.1. Rafael iniciou o upgrade para Laravel 10 + PHP 8.2 em staging em 05/07/2023, com testes passando. O upgrade foi para produção em 11/07/2023. Como mudança associada, o `composer.lock` passou a ser versionado.

## Opções consideradas

1. **Upgrade para Laravel 10 + PHP 8.2** (escolhido)
   - Suporte do framework; correções de segurança e desempenho.
   - A API não mudou nada para fora ( Beatriz confirmou: "o app 3.0 continua usando /api/v1, não precisou de v2").

2. **Permanecer no Laravel 9 / PHP 8.1** (descartado)
   - Versão sem suporte a médio prazo; risco de vulnerabilidades e incompatibilidade com pacotes.

## Decisão
Fazer o upgrade da aplicação para Laravel 10 e PHP 8.2. Versionar o `composer.lock` para garantir reproduzibilidade de dependências.

## Consequências

### Positivas
- Framework e PHP em versões suportadas.
- API externa inalterada (`/api/v1` continua igual; app do paciente não precisou de ajustes).

### Negativas
- Necessidade de ajustes de tipos de retorno depois do upgrade (commit `9e96e89`, "fix: tipos de retorno depois do upgrade").
- Ajustes para o Flysystem 3 (commit `d83fcc2`).

## Relações
- Relates to: ADR-008 (a infraestrutura da AWS suporta PHP 8.2)
- Relates to: ADR-011 (o código de multi-tenancy continuou funcionando após o upgrade)

## Evidências
- Commit: `40d1dc9` (2023-07-11) — "chore: upgrade para laravel 10 e php 8.2"
- Commit: `9e96e89` (2023-07-xx) — "fix: tipos de retorno depois do upgrade"
- Arquivo: `composer.json` (dependências Laravel 10, PHP 8.2)
- Arquivo: `composer.lock` (versioneado a partir deste upgrade)
- Rastro: `contexto/slack/arquitetura.md` — [2023-07-05] "laravel 10 + php 8.2 rodando em staging. testes passando"; [2023-08-01] "o app 3.0 continua usando /api/v1, não precisou de v2".

## Needs Input
Não há registro escrito de testes de regressão específicos executados além dos "testes passando" mencionados no Slack.
