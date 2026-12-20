# ADR-003: Comando `tenants:migrate` para rodar migrations em todos os schemas

## Status
Superseded

## Superseded by
ADR-011 (unificação do multi-tenancy; migration volta a ser `php artisan migrate` normal)

## Data
2019-05-10

## Contexto
Com o isolamento por schema por clínica (ADR-002), cada migration nova de tabela de clínica precisa ser aplicada em todos os schemas `clinica_<slug>`, não apenas no `public`. Rafael ficou responsável por criar um jeito de rodar as migrations em todos os schemas e de criar o schema quando uma clínica nova entra.

## Opções consideradas

1. **Comando `tenants:migrate`** (escolhido)
   - Percorre todos os schemas `clinica_<slug>` e aplica as migrations de `database/migrations/tenant` em cada um.
   - Comandos complementares: `tenants:criar` (cria registro, schema e usuário admin) e registro do tempo por schema (adicionado depois do incidente de 2022).

2. **Migration única no schema `public`** (não viável)
   - Não resolve o isolamento: as tabelas de clínica precisam existir em cada schema.

## Decisão
Criar o comando Artisan `tenants:migrate` que aplica as migrations de `database/migrations/tenant` schema por schema, além do comando `tenants:criar` para provisionar novas clínicas.

## Consequências

### Positivas
- Migrations de clínica são aplicadas em todos os schemas de forma consistente.
- Provisionamento de clínica nova é automatizado (`tenants:criar`).

### Negativas
- O tempo total da migration é a soma do tempo de cada schema; cresce com o número de clínicas.
- Deploy tem estado misto enquanto a migration roda (código novo ativo, parte dos schemas ainda na versão antiga).
- Com 380 clínicas (2022), uma migration que cria índice em tabela grande levava mais de 5 horas, causando erro 500 para clínicas não migradas (incidente de 12/04/2022).

## Relações
- Superseded by: ADR-011

## Evidências
- Commit: `797ec44` (2019-05-10) — "comando tenants:migrate"
- Arquivo: `database/migrations/` (migrations de clínica em `database/migrations/tenant` foram removidas na unificação; o comando deixou de existir)
- Rastro: `docs/ARQUITETURA.md` (julho de 2019) — "as migrations das tabelas da clínica ficam em `database/migrations/tenant` e rodam em todos os schemas com `php artisan tenants:migrate`"
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md` — incidente causado pelo tempo do `tenants:migrate` em 380 schemas.

## Needs Input
Nenhum. A existência e o propósito do comando estão provados pelo código e pelo postmortem.
