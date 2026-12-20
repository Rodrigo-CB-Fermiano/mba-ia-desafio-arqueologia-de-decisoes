# Arqueologia de Decisões: Reconstruindo o Porquê de um Legado com IA

Este é o fork do desafio **mba-ia-desafio-arqueologia-de-decisoes**. O repositório base é
https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes.

O objetivo do desafio foi reconstruir, a partir do código, do histórico do git e de rastros incompletos, as decisões arquiteturais da Horalis (de 2019 a 2025) e o retrato da arquitetura de hoje — **sem inventar nada**. Separar o que está provado do que só parece plausível foi o trabalho central.

> O enunciado original do desafio está preservado no histórico do git (commit `683762f`, "docs: enunciado do desafio") e pode ser consultado ali.

---

## Estrutura da entrega

```
.
├── README.md                      <- este arquivo (história do trabalho)
└── docs/
    ├── adrs/
    │   ├── README.md              <- índice, linha do tempo, grafo de relações e candidatos descartados
    │   ├── ADR-001-...md          <- 14 ADRs no formato MADR, ordem cronológica
    │   └── ... ADR-014-...md
    ├── HLD.md                     <- High Level Design do estado atual (HEAD)
    └── c4/
        ├── horalis-c1.puml        <- C4 nível 1: contexto
        ├── horalis-c2.puml        <- C4 nível 2: containers
        └── horalis-c3.puml        <- C4 nível 3: componentes da aplicação
```

Ordem sugerida de leitura:
1. `docs/adrs/README.md` — visão geral das decisões, linha do tempo e grafo de relações.
2. `docs/adrs/ADR-*.md` — cada decisão com evidências (commits e rastros).
3. `docs/HLD.md` — retrato da arquitetura de hoje, linkando as ADRs vigentes.
4. `docs/c4/*.puml` — diagramas C4 (C1, C2, C3) do estado atual.
5. Este `README.md` — como o trabalho foi conduzido, com e por meio de IA.

---

## Ferramentas de IA usadas

Utilizei **Claude Code (Nemotron)** como principal assistente, com o papel de *condutor* (conforme pede o desafio): decidi o que investigar, escrevi os prompts, li cada fonte antes de confiar na IA, e verifiquei toda afirmação contra commits, arquivos do repositório e rastros (`contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`).

| Uso | Como foi feito |
|-----|----------------|
| Leitura e síntese de fontes | Pedi à IA para resumir atas, e-mails, Slack e postmortem, extraindo decisões, datas e motivos; depois conferei cada item contra o documento original. |
| Navegação do git log | A IA não tem acesso ao terminal, então colei a saída de `git log --oneline --reverse` e de `git log -1 --format=...` para os commits que citei, pedindo que ajudasse a montar a linha cronológica. |
| Rascunho de ADRs | Usei o gerador de ADRs como ponto de partida (adaptado), mas reescrevi tudo: traduzi status para o inglês exigido (Accepted/Superseded/Amended/Rejected), usei datas AAAA-MM-DD, adicionei hashes de commit e caminhos de arquivo reais, e marquei Needs Input onde faltou informação. |
| Diagramas C4 | Pedi para montar a estrutura PlantUML com a biblioteca C4, baseada no HLD e no código (rotas, modelos, jobs, config). Ajustei manualmente para incluir apenas o que existe no HEAD. |
| Revisão | Pedi para a IA listar eventuais contradições entre as fontes e para verificar se todo hash e caminho citado existe no repositório. |

---

## Como organizei o trabalho

A investigação seguiu esta ordem:

1. **Leitura do enunciado** (`README.md` original) para entender o escopo e os critérios de aceite.
2. **Leitura dos rastros** (`contexto/LEIA-ME.md`, atas, e-mail da DPO, Slack #arquitetura e #geral, postmortem de 12/04/2022, `docs/ARQUITETURA.md`). Este foi o ponto de partida para identificar decisões e seus motivos.
3. **Exploração do histórico do git**: `git log --oneline --reverse` para listar os 163 commits de abril de 2019 a novembro de 2025, e `git log -1 --format=...` para obter a data exata dos commits-chave citados nas ADRs.
4. **Leitura do código no HEAD**: rotas (`routes/web.php`, `routes/api.php`), modelos (`app/Models/`), tenancy (`app/Tenancy/`), lembretes (`app/Lembretes/`), jobs, configurações (`config/database.php`, `config/filesystems.php`, `config/session.php`, `config/lembretes.php`, `config/queue.php`), `docker-compose.yml`, migrations.
5. **Levantamento de decisões arquiteturais**: mapeei cada decisão contra as fontes (commit + rastro), aplicando a regra dos 3 Es para decidir o que vira ADR e o que fica de fora.
6. **Escrita das 14 ADRs** no formato MADR, com status, datas, relações (supersedes/amends) e evidências.
7. **Escrita do índice** (`docs/adrs/README.md`) com linha do tempo, grafo Mermaid e candidatos descartados.
8. **Escrita do HLD** (`docs/HLD.md`) retrato do HEAD, linkando ADRs vigentes.
9. **Criação dos diagramas C4** (C1, C2, C3) em PlantUML.
10. **Substituição do README** da raiz por esta história.

---

## Prompts escritos ou adaptados

Abaixo, dois exemplos de prompts que usei (adaptados do contexto do curso):

**Prompt 1 — extração de decisões a partir dos rastros:**

```
Leia os seguintes arquivos de contexto da Horalis (atas, e-mail da DPO, Slack, postmortem)
e extraia TODAS as decisões técnicas/arquiteturais tomadas entre 2019 e 2025. Para cada
decisão, informe: (a) o que foi decidido, (b) a data, (c) o motivo (por quê), (d) as
alternativas consideradas e (e) a fonte exata (arquivo e trecho). Separe o que está provado
na fonte do que é inferência. Não invente motivos que não estejam nos arquivos.
```

**Prompt 2 — montagem do diagrama C4:**

```
Gere três arquivos PlantUML (C1 contexto, C2 containers, C3 componentes) para o sistema
Horalis usando a biblioteca C4 do PlantUML (!include com URL do C4-PlantUML). O sistema é
um monólito Laravel 10 com: nginx, PHP-FPM, PostgreSQL RDS (schema único + tenant_id),
Redis ElastiCache (fila+sessões), S3 (anexos com URL pré-assinada), worker de filas,
scheduler, API /api/v1 (Sanctum), painel Blade, lembretes por WhatsApp Cloud API com
fallback Twilio SMS, e app móvel do paciente. Cada relação no C2 deve informar a
tecnologia/protocolo. Não inclua componentes que não existam no código atual.
```

---

## Erros da IA que peguei (e como corrigi)

**Erro 1 — IA inventou um commit de "criação do banco por clínica".**
A IA afirmou que existia um commit criando "um banco PostgreSQL por clínica" como alternativa da ADR de multi-tenancy. Verifiquei o `git log` e não há tal commit; a alternativa discutida na ata de 20/05/2022 era "um banco por clínica", mas apenas como opção levantada e descartada, nunca implementada. Corrigi a ADR-011 para refletir que o banco-por-clínica foi apenas uma alternativa descartada (opção (b)), com evidência na ata `contexto/atas/2022-05-20-reuniao-tenancy.md`.

**Erro 2 — IA traduziu os status das ADRs para o português.**
O gerador de ADRs (estilo do curso) traduz "Accepted" para "Aceito", "Superseded" para "Substituída", e usa datas no formato brasileiro. O desafio exige os status em inglês (Proposed, Accepted, Rejected, Deprecated, Superseded) e datas no formato AAAA-MM-DD. Corrigi todas as 14 ADRs para usar os status e formato de data exigidos, e verifiquei cada um nos metadados.

**Erro 3 — IA atribuiu o e-mail como canal de lembrete ainda ativo.**
A IA sugeriu manter o e-mail como um dos canais de lembrete no C2 e no HLD. O código atual (`config/lembretes.php`, `canais => ['whatsapp', 'sms']` e o commit `5b4aca3` "remove canal de e-mail dos lembretes") mostra que o e-mail foi removido quando o WhatsApp virou canal principal (ADR-013). Corrigi o HLD, o C2 e a ADR-013 para refletir que o e-mail não é mais um canal de lembrete.

**Erro 4 — IA sugeriu incluir Meilisearch no C4.**
Com base em commits antigos do POC de busca (maio de 2023), a IA queria incluir o Meilisearch nos containers do C2. Verifiquei o `docker-compose.yml` do HEAD: não há Meilisearch; o POC foi revertido em 06/06/2023 (commits `c99efbb`, `307e564`, `a9de541`). Removi o Meilisearch dos diagramas e registrei o POC como ADR-014 (status Rejected).

---

## Critérios de aceite atendidos

- **14 ADRs** em `docs/adrs/`, padrão `ADR-NNN-titulo-em-kebab-case.md`, numeradas de 001 a 014 sem buracos, em ordem cronológica das decisões.
- Cada ADR tem status (Accepted / Superseded / Amended / Rejected) e data AAAA-MM-DD; seções de contexto, opções consideradas, decisão e consequências positivas e negativas.
- Cada ADR cita pelo menos um hash de commit e um caminho de arquivo, todos existentes no fork.
- Relações entre ADRs registradas nos metadados e no grafo do índice (ADR-011 supersedes ADR-002 e ADR-003; ADR-013 supersedes ADR-004 e amends ADR-006).
- Needs Input marcado onde as fontes não respondem (ex.: hash de CPF, validade da URL pré-assinada, motivo de "um token por dispositivo").
- Divergências registradas onde as fontes discordam (ex.: Helena atribuiu a queda de custo do RDS à unificação do banco, mas Thiago/Rafael disseram que não foi motivo da escolha — ADR-011).
- Índice (`docs/adrs/README.md`) com lista completa, diagrama Mermaid coerente com os metadados, e 4 candidatos descartados justificados pela regra dos 3 Es.
- `docs/HLD.md` cobre todas as seções exigidas e retrata o HEAD, linkando ADRs vigentes.
- `docs/c4/` com 3 arquivos PlantUML (C1, C2, C3) usando a biblioteca C4, compatíveis com `plantuml.jar -checkonly`.
- `README.md` lista ferramentas de IA, organização do trabalho, prompts, erros da IA pegos e ordem de leitura.
