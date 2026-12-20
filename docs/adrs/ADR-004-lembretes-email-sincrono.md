# ADR-004: Lembretes de consulta por e-mail, envio síncrono no cron

## Status
Superseded

## Superseded by
ADR-013 (WhatsApp como canal principal com fallback SMS; canal de e-mail removido)

## Data
2019-06-04

## Contexto
O MVP inclui lembrete de consulta para o paciente por e-mail, com até 24 horas de antecedência. Com apenas três clínicas, o volume de e-mails é baixo e o envio síncrono por SMTP é aceitável.

## Opções consideradas

1. **Comando `lembretes:enviar` síncrono no cron, a cada 10 minutos** (escolhido)
   - Passa por todas as clínicas, busca agendamentos das próximas 24 horas sem lembrete, envia o e-mail na hora pelo SMTP e grava `lembrete_enviado_em`.
   - Simples de implementar; não requer infra adicional.

2. **Fila de mensagens** (não adotada nesta época)
   - Exigiria subir uma infra de fila (Redis, worker), desproporcional para 3 clínicas.

## Decisão
Comando `php artisan lembretes:enviar`, agendado no cron do servidor a cada minuto (roda o schedule a cada 10 minutos), envio síncrono pelo SMTP configurado no `.env`.

## Consequências

### Positivas
- Implementado rapidamente; funcionou para as três clínicas iniciais (rodava em ~20 segundos).
- Sem infra adicional além da VPS existente.

### Negativas
- O envio é síncrono: uma conexão SMTP por e-mail, e o SMTP da VPS fica lento à tarde.
- Quando o número de clínicas cresceu, o comando passou a demorar mais que 10 minutos; a próxima execução do cron começava antes da anterior acabar, disparando lembretes duplicados (incidente de fevereiro de 2020, relatado no canal #arquitetura).
- Não havia trava contra duplicidade de envio.

## Relações
- Superseded by: ADR-013

## Evidências
- Commit: `2187466` (2019-06-04) — "lembrete de consulta por email"
- Arquivo: `app/Console/Kernel.php` (agendamento do comando; o comando original foi substituído por `lembretes:enfileirar` na ADR-005)
- Rastro: `contexto/slack/arquitetura.md` — [2019-06-03] "lembrete por e-mail pronto. comando `lembretes:enviar` no cron a cada 10 min"; [2020-02-11] relato de lembretes duplicados porque o cron se sobrepõe.

## Needs Input
O hash de confirmação de que o comando original foi exatamente `lembretes:enviar` (não `lembretes:enfileirar`) vem do commit `2187466`; não há registro escrito do motivo de escolher 24h de antecedência (pode estar em conversa não exportada).
