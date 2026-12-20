# Índice das ADRs — Horalis

Este documento é a porta de entrada das decisões arquiteturais da Horalis, de 2019 a 2025. Todas as ADRs estão em `docs/adrs/` no formato MADR, com ciclo de vida (status) e evidências (commits e rastros).

## Linha do tempo das ADRs

| # | Título | Status | Data | Link |
|---|--------|--------|------|------|
| ADR-001 | Monolito Laravel com Blade, sem front-end separado | Accepted | 2019-04-01 | [ADR-001](./ADR-001-monolito-laravel-blade.md) |
| ADR-002 | Isolamento por schema por clínica (multi-tenancy) | Superseded | 2019-05-08 | [ADR-002](./ADR-002-isolamento-schema-por-clinica.md) |
| ADR-003 | Comando `tenants:migrate` para rodar migrations em todos os schemas | Superseded | 2019-05-10 | [ADR-003](./ADR-003-comando-tenants-migrate.md) |
| ADR-004 | Lembretes de consulta por e-mail, envio síncrono no cron | Superseded | 2019-06-04 | [ADR-004](./ADR-004-lembretes-email-sincrono.md) |
| ADR-005 | Fila Redis com worker dedicado para envio de lembretes | Accepted | 2020-02-17 | [ADR-005](./ADR-005-fila-redis-worker-lembretes.md) |
| ADR-006 | Interface `CanalLembrete` e canal de SMS (Twilio) | Amended | 2020-03-12 | [ADR-006](./ADR-006-interface-canal-lembrete-sms.md) |
| ADR-007 | API REST versionada `/api/v1` com autenticação Sanctum | Accepted | 2021-03-02 | [ADR-007](./ADR-007-api-rest-sanctum.md) |
| ADR-008 | Migração da VPS para AWS (RDS, ElastiCache, load balancer) | Accepted | 2021-06-15 | [ADR-008](./ADR-008-migracao-para-aws.md) |
| ADR-009 | Anexos no S3 com URL pré-assinada e sessões no Redis | Accepted | 2021-08-17 | [ADR-009](./ADR-009-anexos-s3-sessoes-redis.md) |
| ADR-010 | Criptografia de campos `cpf` e `notas_clinicas` + hash do CPF para busca | Accepted | 2022-05-12 | [ADR-010](./ADR-010-criptografia-cpf-notas-clinicas.md) |
| ADR-011 | Unificação do multi-tenancy — schema único com `tenant_id` e escopo global | Accepted | 2022-06-28 | [ADR-011](./ADR-011-unificacao-multi-tenancy-tenant-id.md) |
| ADR-012 | Upgrade para Laravel 10 e PHP 8.2 | Accepted | 2023-07-11 | [ADR-012](./ADR-012-upgrade-laravel-10-php-8-2.md) |
| ADR-013 | WhatsApp como canal principal dos lembretes, com fallback para SMS; e-mail removido | Accepted | 2023-09-12 | [ADR-013](./ADR-013-whatsapp-canal-principal-sms-fallback.md) |
| ADR-014 | POC de busca de pacientes com Laravel Scout + Meilisearch, revertido | Rejected | 2023-06-06 | [ADR-014](./ADR-014-poc-scout-meilisearch-revertido.md) |

## Grafo de relações entre ADRs

O diagrama abaixo mostra as relações declaradas nos metadados de cada ADR (supersedes / superseded by / amends / amended by / relates to). Uma seta por par de ADRs relacionadas.

```mermaid
graph LR
    A001[ADR-001<br>Monolito Laravel+Blade<br>Accepted]
    A002[ADR-002<br>Schema por clínica<br>Superseded]
    A003[ADR-003<br>tenants:migrate<br>Superseded]
    A004[ADR-004<br>Lembretes email síncrono<br>Superseded]
    A005[ADR-005<br>Fila Redis + worker<br>Accepted]
    A006[ADR-006<br>CanalLembrete + SMS<br>Amended]
    A007[ADR-007<br>API /api/v1 + Sanctum<br>Accepted]
    A008[ADR-008<br>Migração AWS<br>Accepted]
    A009[ADR-009<br>Anexos S3 + sessões Redis<br>Accepted]
    A010[ADR-010<br>Criptografia CPF/notas<br>Accepted]
    A011[ADR-011<br>Schema único + tenant_id<br>Accepted]
    A012[ADR-012<br>Laravel 10 + PHP 8.2<br>Accepted]
    A013[ADR-013<br>WhatsApp principal + SMS fallback<br>Accepted]
    A014[ADR-014<br>POC Scout/Meilisearch<br>Rejected]

    A011 -->|supersedes| A002
    A011 -->|supersedes| A003
    A013 -->|supersedes| A004
    A013 -->|amends| A006
    A005 -.->|relates to| A004
    A005 -.->|relates to| A008
    A009 -.->|relates to| A008
    A010 -.->|relates to| A011
    A007 -.->|relates to| A011
    A001 -.->|relates to| A007
```

Legenda: setas sólidas = relação de substituição ou emenda (declarações nos metadados); setas tracejadas = relação de associação (`relates to`).

## Candidatos avaliados que não viraram ADR

A seguir, candidatos a decisão arquitetural que examinei e concluí que **não pedem ADR**, aplicando a regra dos 3 Es (a decisão precisa ser **E**strutural, **E**vidente e **E**stável):

| # | Candidato | Evidência | Por que não pede ADR (regra dos 3 Es) |
|---|-----------|-----------|---------------------------------------|
| C-1 | Correção de fuso horário nos lembretes (lembrete saía 3h adiantado) | Commit `81c9949` (2022-11-08), `contexto/slack/geral.md` | Não é **estrutural**: foi uma correção de bug (comparação de horário em UTC vs fuso de Brasília). Não muda a arquitetura nem introduz novo componente. |
| C-2 | Campo `convenio` na tabela `agendamentos` | Commit `bc6e413` (2022-04-11) | Não é **estrutural**: é um campo novo em tabela existente, sem impacto em componentes, interfaces ou modelo de integração. |
| C-3 | Upgrade do PostgreSQL 13 → 15 → 16 | Commits `3962b4f` (2023-04-11) e `c83bd4a` (2024-05-14) | Não é uma **decisão arquitetural**: é upgrade de versão de infraestrutura já adotada (PostgreSQL continua sendo o banco; não muda stack nem modelo de dados). |
| C-4 | Troca do php-cs-fixer pelo Pint (formatador de código) | Commits `d179407` e `97ab0bf` (2023-01-10) | Não é **estrutural** nem **decisão de arquitetura**: é ferramenta de formatação de código, sem impacto em runtime, componentes ou interfaces. |

## Fontes utilizadas

- Código-fonte do repositório (HEAD da branch `main`)
- Histórico de commits do git (abril de 2019 a novembro de 2025)
- `docs/ARQUITETURA.md` (arquitetura de 2019)
- `docs/postmortems/2022-04-12-deploy-travado.md`
- `contexto/atas/2019-04-02-kickoff-tecnico.md`
- `contexto/atas/2022-05-20-reuniao-tenancy.md`
- `contexto/emails/2022-05-03-dpo-criptografia.md`
- `contexto/slack/arquitetura.md`
- `contexto/slack/geral.md`
- `contexto/LEIA-ME.md`
