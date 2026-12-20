# ADR-011: Unificação do multi-tenancy — schema único com `tenant_id` e escopo global

## Status
Accepted

## Supersedes
ADR-002 (isolamento por schema por clínica)
ADR-003 (comando `tenants:migrate`)

## Data
2022-06-28

## Contexto
O `tenants:migrate` levava 5h30 para passar pelos 380 schemas (incidente de 12/04/2022, veja `docs/postmortems/2022-04-12-deploy-travado.md`). Durante o deploy, schemas já migrados e não migrados conviviam com o código novo; clínicas não migradas recebiam erro 500. O tempo de migration cresce com o número de clínicas (previsão de 600 até o fim de 2023). A DPO orientou que a unificação só começa depois da criptografia de campos (ADR-010), que já estava em produção desde 17/05/2022.

## Opções consideradas

### (a) Manter schema por clínica, rodando migrations em paralelo por schema
- Protótipo de Juliana: 8 processos em paralelo reduziriam 5h30 para ~50 minutos.
- **Descartada.** Só reduz o tempo; não muda a natureza do problema. O tempo continua crescendo com o número de clínicas; o deploy continua tendo estado misto; paralelismo limitado pela carga do banco; índices em tabelas grandes em paralelo podem derrubar o desempenho.

### (b) Um banco por clínica
- Levantada por Thiago por completude.
- **Descartada.** Piora o problema de migração (380 bancos em vez de 380 schemas) e complica o custo e gestão de conexões (limite de conexões do RDS já é preocupação).

### (c) Schema único com Row Level Security (RLS) do Postgres
- Trazida por Beatriz por completude.
- **Descartada.** Conflita com o pool de conexões (precisa setar variável de sessão a cada request/transação; risco de uma requisição herdar a variável da anterior e enxergar dados de outra clínica). Ninguém do time domina RLS; erros nas políticas são difíceis de perceber em testes.

### (d) Schema único com coluna `tenant_id` e escopo global na aplicação (escolhida)
- Proposta de Rafael e Marcos.
- Todas as tabelas de clínica passam a ter `tenant_id`.
- Trait `BelongsToTenant` aplica escopo global que filtra por `tenant_id` e preenche o campo na criação.
- Middleware `IdentificarTenant` identifica a clínica do usuário logado (ou do token, na API); jobs carregam o `tenant_id` no payload.
- Comando `tenants:migrate` deixa de existir; volta a ser `php artisan migrate` normal.
- A migration passa a rodar uma vez só, independentemente do número de clínicas; o deploy deixa de ter estado misto.

## Decisão
Unificar em um schema único (`public`) com coluna `tenant_id` em todas as tabelas de clínica. Escopo global via trait `BelongsToTenant` e middleware `IdentificarTenant`. Remover o isolamento por schema (`clinica_<slug>`). Migration roda uma vez só. Janela de migração em produção em sábado, fora do horário comercial, concluída em 27/06/2022.

## Consequências

### Positivas
- Migration roda uma vez só, independentemente do número de clínicas.
- Deploy não tem mais estado misto: ou a tabela tem a coluna nova para todo mundo, ou não tem para ninguém.
- Número de conexões e volume de metadados caem; provavelmente dá para usar uma instância de RDS menor (efeito colateral bem-vindo, não foi motivo da escolha — Rafael pediu para não vender como economia).
- Resolve o incidente de 12/04/2022 (deploy travado por migration lenta).

### Negativas
- A separação física deixa de existir; uma consulta que fuja do escopo global (SQL cru, `DB::table`, `withoutGlobalScopes`) pode vazar dados de outra clínica.
- Mitigação: testes de isolamento entre clínicas na suíte de testes e revisão obrigatória de qualquer uso de `withoutGlobalScopes` ou `DB::table`.
- Aumento do peso de dados sensíveis em texto claro (mitigado pela criptografia de ADR-010).

## Relações
- Supersedes: ADR-002, ADR-003
- Relates to: ADR-010 (condição prévia: criptografia de campos antes da unificação)
- Relates to: ADR-007 (a API identifica o tenant pelo dono do token, commit `9356b12`)

## Evidências
- Commit: `396964c` (2022-06-07) — "feat: escopo global de tenant nos models"
- Commit: `e75b0d0` (2022-06-08) — "feat: middleware IdentificarTenant"
- Commit: `08fab1a` (2022-06-09) — "feat: tabelas da clínica no schema public com tenant_id"
- Commit: `827b1b7` (2022-06-28) — "refactor: remove schema por clínica"
- Commit: `9356b12` (2022-06-xx) — "fix(api): tenant identificado pelo dono do token"
- Arquivo: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Tenancy/TenantContext.php`, `app/Http/Middleware/IdentificarTenant.php`
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` — decisão (d) escolhida, riscos discutidos, plano de migração.
- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` — condição para unificar.
- Rastro: `docs/postmortems/2022-04-12-deploy-travado.md` — incidente que motivou a reavaliação.
- Rastro: `contexto/slack/arquitetura.md` — [2022-06-27] "janela de sábado concluída, contagens batendo em todas as tabelas".

## Needs Input
Não há registro escrito da data exata da decisão final (a reunião foi 20/05/2022; a execução foi junho de 2022; usamos 2022-06-28, data do commit `827b1b7` que remove o schema por clínica).
