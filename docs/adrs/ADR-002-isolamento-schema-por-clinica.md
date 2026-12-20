# ADR-002: Isolamento por schema por clínica (multi-tenancy)

## Status
Superseded

## Superseded by
ADR-011 (unificação do multi-tenancy em schema único com `tenant_id`)

## Data
2019-05-08

## Contexto
O sistema guarda dados de saúde de pacientes, que a LGPD trata como dados sensíveis. O advogado da empresa (Dr. Otávio) recomendou que os dados de cada clínica ficassem isolados uns dos outros da forma mais forte viável, para que um erro de programação não exponha pacientes de uma clínica para outra. Com apenas três clínicas no MVP, o isolamento físico por schema era viável.

## Opções consideradas

1. **Um schema por clínica** (`clinica_<slug>`) (escolhido)
   - Dados de cada clínica em tabelas separadas no mesmo banco PostgreSQL.
   - Uma consulta esquecida sem filtro não enxerga outra clínica.
   - Orientação direta do advogado da empresa por causa da LGPD.

2. **Banco único com coluna `clinica_id` em cada tabela** (descartada)
   - Risco de vazamento de dados entre clínicas: basta uma consulta sem o filtro `clinica_id` para mostrar dados de outra clínica.
   - Com schemas separados, esse risco não existe.

## Decisão
Isolamento por um schema por clínica no banco PostgreSQL. Cada clínica ganha seu próprio schema `clinica_<slug>` com as mesmas tabelas (profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos, anexos). O schema `public` guarda apenas `tenants` e `users`. O middleware `DefinirSchemaTenant` troca o `search_path` da conexão para `clinica_<slug>, public` em cada requisição.

## Consequências

### Positivas
- Isolamento físico forte entre clínicas, alinhado à recomendação legal/LGPD.
- Uma migration ou consulta com bug não vaza dados de outra clínica.

### Negativas
- O tempo de migrations cresce linearmente com o número de clínicas (`tenants:migrate` percorre schema por schema).
- Deploy cria um estado misto (parte das clínicas no schema novo, parte no antigo) enquanto a migration roda.
- Complexidade operacional: comando próprio `tenants:migrate` e `tenants:criar`; migrations de clínica vão em `database/migrations/tenant`.
- Com 380 clínicas (abril de 2022), uma migration levava cerca de 5h30, causando indisponibilidade durante o deploy (incidente de 12/04/2022, veja `docs/postmortems/2022-04-12-deploy-travado.md`).

## Relações
- Superseded by: ADR-011 (schema único com `tenant_id`)

## Evidências
- Commit: `7a4da6a` (2019-05-08) — "schema por clinica: migrations da clinica separadas e search_path no middleware"
- Arquivo: `app/Http/Middleware/IdentificarTenant.php` (sucessor do middleware original; mostra o padrão de identificação de tenant)
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md` — seção "Dados das clínicas e LGPD": decidido isolamento por schema por clínica.
- Rastro: `docs/ARQUITETURA.md` (julho de 2019) — descreve o schema por clínica e o middleware `DefinirSchemaTenant`.

## Needs Input
Nenhum. O motivo (LGPD/isolamento) está registrado na ata e no documento de arquitetura de 2019.
