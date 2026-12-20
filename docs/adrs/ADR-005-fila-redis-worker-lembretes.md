# ADR-005: Fila Redis com worker dedicado para envio de lembretes

## Status
Accepted

## Data
2020-02-17

## Contexto
Com o crescimento do número de clínicas, o comando `lembretes:enviar` (ADR-004) passou a demorar mais que o intervalo de 10 minutos do cron. Em 11/02/2020, a execução das 18h levou 14 minutos; a próxima execução começou antes da anterior terminar e os mesmos agendamentos receberam o lembrete duas ou três vezes. A Clínica Movimento reclamou.

## Opções consideradas

1. **`withoutOverlapping` no schedule** (paliativo, rejeitado como solução completa)
   - Impede sobreposição, mas a execução seguinte é pulada e os lembretes atrasam. Resolve a duplicação, não o tempo.

2. **Driver de fila `database`** (descartado)
   - O worker faria polling e lock na tabela `jobs` o tempo todo, pesando no Postgres, que já fica apertado na VPS à tarde.
   - Dúvida sobre em qual schema a tabela `jobs` ficaria (multi-tenancy por schema).

3. **SQS (AWS)** (descartado)
   - A Horalis não estava na AWS; não havia motivo para abrir conta só para fila.

4. **Redis + worker dedicado** (escolhido)
   - Leve, já considerado para o futuro; sobe um container de Redis na VPS e um worker em container separado.
   - O comando vira `lembretes:enfileirar`: seleciona o que tem que sair e despacha um job por lembrete.
   - Job `EnviarLembreteAgendamento`, na fila `notificacoes` (separada da `default`).
   - Trava por agendamento via lock no cache para não despachar o mesmo lembrete duas vezes.

## Decisão
Substituir o envio síncrono por fila Redis com worker dedicado. O comando `lembretes:enviar` vira `lembretes:enfileirar` (apenas seleciona e despacha jobs). Criar o job `EnviarLembreteAgendamento` na fila `notificacoes`, com lock no cache por agendamento para evitar duplicidade.

## Consequências

### Positivas
- O enfileirar passou de ~14 minutos para ~3 segundos.
- Sem lembretes duplicados desde o deploy (17/02/2020).
- O worker consome a fila no próprio ritmo; o cron não se sobrepõe mais.

### Negativas
- Nova infra: container de Redis e container de worker na VPS (depois migrado para ElastiCache na AWS, ADR-008/ADR-009).
- Complexidade operacional: supervisionar o worker (supervisor), lidar com jobs falhos.

## Relações
- Relates to: ADR-004 (substitui o envio síncrono por fila; o canal de e-mail ainda era usado até a ADR-013)
- Relates to: ADR-008 (migração para AWS moveu o Redis para ElastiCache)

## Evidências
- Commit: `e4cf1d5` (2020-02-12) — "redis e worker no docker-compose"
- Commit: `d79772d` (2020-02-17) — "lembretes:enviar vira lembretes:enfileirar"
- Arquivo: `app/Jobs/EnviarLembreteAgendamento.php` (job atual, ainda na fila `notificacoes`)
- Rastro: `contexto/slack/arquitetura.md` — [2020-02-11 a 2020-02-17] discussão da fila, escolha do Redis, deploy do worker.

## Needs Input
Não há registro escrito da decisão de usar a fila `notificacoes` separada da `default` (apenas a justificativa informal no Slack: "separa da default pq vai ter outras coisas lá").
