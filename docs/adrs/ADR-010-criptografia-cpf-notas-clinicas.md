# ADR-010: Criptografia de campos `cpf` e `notas_clinicas` + hash do CPF para busca

## Status
Accepted

## Data
2022-05-12

## Contexto
Antes de unificar o banco de dados em um schema único (ADR-011), a DPO Paula Mendes foi consultada sobre a unificação. Em 03/05/2022, ela orientou que a unificação só aconteça depois que a criptografia de campos estiver em produção e os dados existentes convertidos. Especificamente: `cpf` e `notas_clinicas` criptografados campo a campo (cast `encrypted` do Laravel), e uma coluna `cpf_hash` (HMAC-SHA256 com chave própria) para permitir a busca por CPF.

## Opções consideradas

1. **Criptografia em nível de campo com cast `encrypted` do Laravel + `cpf_hash` (HMAC-SHA256)** (escolhida)
   - Quem olhar diretamente a tabela vê texto embaralhado; só a aplicação, com a chave, consegue ler.
   - A busca por CPF compara a impressão digital (hash com chave), que não permite voltar ao número.
   - A chave de criptografia fica separada do banco.

2. **Criptografia em repouso do banco (RDS)** (rejeitada como insuficiente)
   - Protege contra alguém levar o disco ou um backup, não contra acesso pela aplicação nem contra consultas mal escritas.

3. **Buscar por CPF criptografado diretamente** (não viável)
   - CPF criptografado não pode ser pesquisado diretamente; precisa do hash ao lado.

## Decisão
Criptografar `cpf` e `notas_clinicas` com o cast `encrypted` do Laravel; adicionar coluna `cpf_hash` (HMAC-SHA256 com chave `app.cpf_hash_key`) na tabela `pacientes`; gerar o hash no evento `saving` do model; converter dados existentes em todos os schemas com um comando dedicado. A unificação do banco só começa depois disso estar em produção.

## Consequências

### Positivas
- Atende à exigência da DPO antes da unificação do banco.
- Dados sensíveis (CPF, notas clínicas) não ficam em texto claro na tabela.
- Busca por CPF continua funcionando (a recepção busca por CPF o tempo todo).
- Condição prévia para a unificação do multi-tenancy (ADR-011).

### Negativas
- Complexidade adicional: chave de criptografia gerenciada separadamente; cast personalizado `encrypted`.
- Dados existentes precisam ser convertidos em todos os schemas (comando `criptografar-dados-existentes` ou similar).
- O campo `cpf` está oculto (`hidden`) nas serializações do model.

## Relações
- Relates to: ADR-011 (condição prévia para a unificação; a criptografia reduz o risco de perder a separação física por schema)
- Relates to: ADR-002 (a criptografia mitiga o risco de unificar schemas)

## Evidências
- Commit: `1be1d22` (2022-05-10) — "feat: criptografia de cpf e notas clínicas"
- Commit: `98ff77d` (2022-05-12) — "feat: busca de paciente por cpf com hash"
- Commit: `1896d92` (2022-05-xx) — "chore: comando para criptografar dados existentes"
- Arquivo: `app/Models/Paciente.php` (cast `cpf => 'encrypted'`, `cpf_hash`, evento `saving` que gera `HashCpf::gerar`)
- Arquivo: `app/Models/Agendamento.php` (cast `notas_clinicas => 'encrypted'`)
- Arquivo: `app/Criptografia/HashCpf.php` (HMAC-SHA256 com `config('app.cpf_hash_key')`)
- Rastro: `contexto/emails/2022-05-03-dpo-criptografia.md` — orientação da DPO Paula Mendes: criptografia campo a campo, hash para busca, unificar só depois.
- Rastro: `contexto/atas/2022-05-20-reuniao-tenancy.md` — "A unificação só começa depois que estiver em produção a criptografia de campos pedida pela DPO".

## Needs Input
Não há registro escrito de quem escolheu HMAC-SHA256 especificamente (a DPO sugeriu "um valor calculado a partir do número com uma chave secreta (um hash com chave)").
