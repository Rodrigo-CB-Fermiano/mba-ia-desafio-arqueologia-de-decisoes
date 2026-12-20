# ADR-006: Interface `CanalLembrete` e canal de SMS (Twilio)

## Status
Amended

## Amended by
ADR-013 (WhatsApp como canal principal com fallback SMS; cadeia de canais)

## Data
2020-03-12

## Contexto
As clínicas relataram que pacientes não leem e-mail; as faltas subiram. A recepção pediu SMS. Helena Duarte confirmou com 6 clínicas. Foi decidido adicionar SMS como canal de lembrete, mantendo o e-mail como opção. Para permitir múltiplos canais sem modificar o job a cada novo canal, foi criada uma interface de canal.

## Opções consideradas

1. **Interface `CanalLembrete` com `enviar($paciente, $mensagem)`** (escolhida)
   - O e-mail vira uma implementação da interface.
   - O SMS é outra implementação (Twilio).
   - Quando vier WhatsApp, é só mais uma implementação.
   - Um canal para todo mundo, configurado no `.env` (por enquanto simples).

2. **Chamar o Twilio diretamente no job** (descartada)
   - Acopla o job a um provedor específico; toda mudança de canal exigiria mexer no job.

3. **WhatsApp oficial** (deixado para o futuro)
   - Helena lembrou que "um dia vai ter WhatsApp", mas é mais burocrático. Fica preparado pela interface.

## Decisão
Criar a interface `App\Lembretes\CanalLembrete` (`nome()`, `aceita()`, `enviar()`). Implementar canal de e-mail (já existente) e canal de SMS via Twilio. Credenciais do Twilio no `.env` de produção, passadas pelo cofre de senhas. Um canal para todo mundo, configurado no `.env`.

## Consequências

### Positivas
- O job `EnviarLembreteAgendamento` não precisa ser modificado para adicionar um novo canal.
- SMS entregue em produção nas 3 parceiras a partir de 16/03/2020.
- A interface se pagou: em 2023, o WhatsApp foi adicionado como mais uma implementação sem mexer no job (ADR-013).

### Negativas
- Por enquanto um único canal para todas as clínicas (configurado no `.env`); não há escolha por clínica.
- O SMS é pago por mensagem; custo operacional contínuo.

## Relações
- Amended by: ADR-013
- Relates to: ADR-004 (e-mail era uma implementação do canal, removida na ADR-013)
- Relates to: ADR-005 (o job continua usando a fila Redis)

## Evidências
- Commit: `850b301` (2020-03-10) — "interface de canal pros lembretes"
- Commit: `8aad430` (2020-03-12) — "canal de sms (twilio)"
- Arquivo: `app/Lembretes/CanalLembrete.php` (interface ainda em uso no HEAD)
- Arquivo: `app/Lembretes/Canais/SmsTwilio.php` (implementação SMS ainda em uso)
- Rastro: `contexto/slack/arquitetura.md` — [2020-03-10] "cria uma interface `CanalLembrete` com `enviar($paciente, $mensagem)`, e o e-mail vira só uma implementação dela"; [2020-03-12] "conta do Twilio criada. credenciais no .env de produção".

## Needs Input
Não há registro escrito de quem decidiu que o canal seria "um para todo mundo, configurado no .env" em vez de por clínica (a Juliana perguntou "quem escolhe o canal? a clínica nas configurações?" e Rafael respondeu que era por enquanto simples).
