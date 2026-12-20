# ADR-013: WhatsApp como canal principal dos lembretes, com fallback para SMS; e-mail removido

## Status
Accepted

## Supersedes
ADR-004 (canal de e-mail dos lembretes removido)

## Amends
ADR-006 (interface `CanalLembrete` ganha WhatsApp e padrão de fallback; SMS deixa de ser o único canal alternativo ao e-mail)

## Data
2023-09-12

## Contexto
Desde 2020, as clínicas pediam WhatsApp porque pacientes não leem e-mail. Um piloto com 40 clínicas em julho-agosto de 2023 mostrou faltas caindo de 18% para 11%. Em 12/09/2023, o WhatsApp tornou-se o canal principal dos lembretes em todas as clínicas; o SMS fica de fallback. O WhatsApp só é enviado para pacientes com `aceita_whatsapp` marcado; sem aceite, ou se a mensagem falhar, sai SMS como antes.

## Opções consideradas

1. **WhatsApp pela Cloud API da Meta, direto** (escolhido)
   - Template aprovado no gerenciador da Meta e uma chamada HTTP por lembrete.
   - Não paga intermediário (BSP) que cobraria por mensagem em cima do que a Meta já cobra.
   - Menos um intermediário guardando dado de paciente.

2. **WhatsApp via BSP (Business Solution Provider)** (descartado)
   - Dois BSPs foram avaliados; cobram por mensagem em cima do que a Meta já cobra.
   - Seria mais um intermediário guardando dado de paciente.

3. **Ficar só no SMS** (descartado)
   - O SMS deu 18% de faltas no piloto (paciente lê menos que WhatsApp).
   - É caro por mensagem.

4. **Manter e-mail como canal** (removido)
   - Pacientes não leem e-mail; o canal de e-mail é removido da configuração (`config('lembretes.canais')` passa a ser `['whatsapp', 'sms']`).

## Decisão
WhatsApp como canal principal via Cloud API da Meta (template `lembrete_consulta`), SMS como fallback via Twilio, e-mail removido. Implementado como mais uma implementação do `CanalLembrete` (ADR-006), com uma cadeia `CanalComFallback` que tenta o WhatsApp e cai para o SMS. O campo `aceita_whatsapp` fica no cadastro do paciente no painel (entra no app na próxima versão). Configuração: `config('lembretes.canais') = ['whatsapp', 'sms']`.

## Consequências

### Positivas
- Faltas caíram de 18% para 11% no piloto (40 clínicas).
- O job `EnviarLembreteAgendamento` quase não precisou de mudanças (a interface de 2020 se pagou).
- Fallback automático para SMS se o WhatsApp falhar.

### Negativas
- Dependência da Cloud API da Meta (template precisa ser aprovado).
- O aceite `aceita_whatsapp` ainda não está no app do paciente (entra na próxima versão).

## Relações
- Supersedes: ADR-004 (canal de e-mail removido)
- Amends: ADR-006 (adiciona WhatsApp e padrão de fallback)
- Relates to: ADR-005 (o job continua usando a fila Redis na fila `notificacoes`)

## Evidências
- Commit: `16d93d2` (2023-09-12) — "feat: whatsapp como canal principal com fallback para sms"
- Commit: `e1dc55f` (2023-09-xx) — "feat: opt-in de whatsapp no cadastro do paciente"
- Commit: `174d1ba` (2023-09-xx) — "feat: canal de whatsapp pela cloud api"
- Commit: `5b4aca3` (2023-09-xx) — "chore: remove canal de e-mail dos lembretes"
- Arquivo: `config/lembretes.php` (`canais => ['whatsapp', 'sms']`, configuração do WhatsApp Cloud e SMS)
- Arquivo: `app/Lembretes/CanalComFallback.php` (cadeia de fallback)
- Arquivo: `app/Lembretes/Canais/WhatsAppCloud.php` (Cloud API da Meta)
- Arquivo: `app/Models/Paciente.php` (campo `aceita_whatsapp`)
- Rastro: `contexto/slack/arquitetura.md` — [2023-09-12] "o WhatsApp é o canal principal dos lembretes em todas as clínicas. SMS fica de fallback"; [2023-09-12] "entrou como mais uma implementação do `CanalLembrete`, com uma cadeia que tenta o whatsapp e cai pro sms"; [2020-03-10] "um dia vai ter WhatsApp, deixa preparado" (referência à ADR-006).

## Needs Input
Não há registro escrito da decisão de usar o template `lembrete_consulta` especificamente (definido como default em `config/lembretes.php`).
