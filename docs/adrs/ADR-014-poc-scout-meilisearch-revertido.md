# ADR-014: POC de busca de pacientes com Laravel Scout + Meilisearch, revertido

## Status
Rejected

## Data
2023-06-06

## Contexto
As clínicas grandes reclamavam da busca de pacientes: se a recepção digita o nome com erro ou sem acento, não acha. Em 09/05/2023, Marcos e Thiago propuseram testar a busca com Laravel Scout + Meilisearch (um buscador que tolera erros de digitação, ex: "Joao Sauza" acha "João Souza"). O teste foi aprovado por duas semanas para trazer números. O Meilisearch foi subido em um container ao lado do worker.

## Opções consideradas

1. **Laravel Scout + Meilisearch** (testado, depois revertido)
   - Indexação inicial feita; busca por nome do painel usando o Scout.
   - Problema: o Meilisearch reiniciou de madrugada e atualizações se perderam (índice da Clínica Serra Azul desatualizado).
   - Resultado: não compensou. É mais um serviço para manter (índice, reindexação quando falha, backup, alerta); para o volume atual a diferença foi pequena. A maior clínica tem ~30 mil pacientes; a busca no banco dá conta.

2. **Melhorar o filtro por nome no banco** (adotado depois do revert)
   - Para o volume atual, a busca no banco é suficiente; se precisar, dá para melhorar o filtro por nome.

3. **Manter o Scout/Meilisearch em produção** (descartado)
   - Rafael aprovou o revert em 06/06/2023: "tranquilo, era pra isso que servia o teste. pode reverter".

## Decisão
Reverter o POC: retirar o Scout, o Meilisearch do compose e a busca nova. Três reverts na main (06/06/2023). A busca de pacientes continua no banco de dados, com filtro por nome. O container do Meilisearch foi desligado em 07/06/2023.

## Consequências

### Positivas
- Um serviço a menos para manter (sem índice, sem reindexação, sem backup, sem alerta do Meilisearch).
- Decisão baseada em números do teste, não em suposição.

### Negativas
- Busca de pacientes por nome continua sem tolerar erros de digitação ou acento (reclamação das clínicas grandes permanece, mas não é crítica para o volume atual).

## Relações
- Relates to: ADR-007 (a busca por nome no painel não é parte da API v1)

## Evidências
- Commit: `a08461f` (2023-05-16) — "feat: busca de pacientes com scout (poc)"
- Commit: `0494bd3` (2023-05-xx) — "chore: meilisearch no compose"
- Commit: `8629f57` (2023-05-xx) — "feat: indexa pacientes no meilisearch"
- Commit: `c99efbb` (2023-06-06) — Revert "feat: busca de pacientes com scout (poc)"
- Commit: `307e564` (2023-06-06) — Revert "chore: meilisearch no compose"
- Commit: `a9de541` (2023-06-06) — Revert "feat: indexa pacientes no meilisearch"
- Arquivo: `docker-compose.yml` (não contém mais Meilisearch no HEAD)
- Rastro: `contexto/slack/geral.md` — [2023-05-09 a 2023-06-07] proposta do teste, execução, problemas de índice, decisão de revert.

## Needs Input
Não há registro escrito dos números exatos do teste (tempo de busca, taxa de acerto) que levaram à decisão de revert; apenas a conclusão qualitativa de que "não compensou".
