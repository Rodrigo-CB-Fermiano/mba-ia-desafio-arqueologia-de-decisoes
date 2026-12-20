# High Level Design — Horalis (estado atual, HEAD do repositório)

Este documento retrata a Horalis como ela está no HEAD da branch `main`, conferido no código-fonte. Quando uma escolha descrita tem uma ADR vigente, ela é linkada.

---

## 1. Objetivo técnico

Sistema de agendamento de consultas para clínicas de pequeno e médio porte. A recepção e os profissionais usam um painel web (Blade) para marcar, remarcar, cancelar e consultar o histórico de atendimentos. Os pacientes usam um app mobile (fora deste repositório) que consome a API REST `/api/v1` para ver horários livres, marcar, ver e cancelar agendamentos. Os pacientes recebem lembretes de consulta por WhatsApp (canal principal) com fallback para SMS.

## 2. Arquitetura geral

É um **monólito Laravel 10 (PHP 8.2)** rodando em contêineres Docker. O painel web é renderizado no servidor em Blade; a API para o app do paciente vive no mesmo monólito, em `routes/api.php`, com versionamento na URL (`/api/v1`). Não há front-end separado nem build de JavaScript para o painel.

O banco de dados é PostgreSQL (RDS na AWS, Postgres 16) com **schema único** e coluna `tenant_id` em todas as tabelas de clínica (multi-tenancy lógico). O isolamento físico por schema por clínica foi abandonado em 2022 ([ADR-011](./docs/adrs/ADR-011-unificacao-multi-tenancy-tenant-id.md)).

Infraestrutura de produção (não representada no repositório, inferida do código e do histórico): duas instâncias da aplicação atrás de um balanceador de carga, banco RDS, Redis ElastiCache (fila, sessões, cache), S3 para anexos, worker de filas e scheduler de tarefas ([ADR-008](./docs/adrs/ADR-008-migracao-para-aws.md), [ADR-009](./docs/adrs/ADR-009-anexos-s3-sessoes-redis.md)).

Decisão inicial de stack ([ADR-001](./docs/adrs/ADR-001-monolito-laravel-blade.md)): monólito Laravel com Blade por domínio do time e prazo curto de MVP.

## 3. Componentes

### Camada de apresentação (painel web)
- **Rotas web** (`routes/web.php`): `/agenda`, `/agendamentos`, `/pacientes`, `/profissionais`, `/lista-espera`, `/anexos/{id}`, `/login`, `/logout`, `/health`.
- **Controladores** (`app/Http/Controllers/`): `AgendaController`, `AgendamentoController`, `AnexoController`, `PacienteController`, `ProfissionalController`, `ListaEsperaController`, `Auth\LoginController`.
- **Views Blade** (`resources/views/`): telas do painel, CSS simples em `public/css/painel.css`.
- **Middleware**: `auth`, `guest`, `tenant` (`IdentificarTenant`), CSRF, etc.

### API para o app do paciente
- **Rotas da API** (`routes/api.php`): grupo `/api/v1` com middleware `auth:sanctum` e `tenant`.
  - `POST /api/v1/auth/token` — login do paciente (Sanctum).
  - `GET /api/v1/horarios` — horários livres de um profissional.
  - `GET /api/v1/agendamentos` — listagem dos agendamentos do paciente.
  - `POST /api/v1/agendamentos` — marcação.
  - `DELETE /api/v1/agendamentos/{id}` — cancelamento.
- **Controladores** (`app/Http/Controllers/Api/V1/`): `AuthController`, `AgendamentoController`, `HorarioController`.
- Decisão de versionamento e autenticação ([ADR-007](./docs/adrs/ADR-007-api-rest-sanctum.md)).

### Camada de aplicação (serviços e domínio)
- `app/Agenda/Disponibilidade.php` — cálculo de horários livres, conflitos e bloqueios.
- `app/Anexos/ArmazenamentoAnexos.php` — guarda anexos no disco S3 e gera URL pré-assinada (validade 10 min).
- `app/Criptografia/HashCpf.php` — HMAC-SHA256 do CPF para busca.
- `app/Tenancy/` — `TenantContext`, `TenantScope` (escopo global `tenant_id`), `BelongsToTenant` (trait).

### Camada de infraestrutura (jobs, eventos, listeners)
- `app/Jobs/EnviarLembreteAgendamento.php` — job na fila `notificacoes` (`tries=3`, `timeout=30`, `backoff=[30,120,300]`).
- `app/Lembretes/` — `CanalLembrete` (interface), `CanalComFallback`, `FabricaDeCanais`, canais `WhatsAppCloud` e `SmsTwilio`, `LogCanal` (dev).
- `app/Events/AgendamentoStatusAlterado.php` — evento disparado na mudança de status.
- `app/Listeners/` — `RegistrarMudancaDeStatus` (log), `AvisarListaEspera` (notifica lista de espera em cancelamento).

### Modelos de dados
`app/Models/`: `Tenant`, `User`, `Paciente`, `Profissional`, `Servico`, `Agendamento`, `Anexo`, `Bloqueio`, `Disponibilidade`, `ListaEspera`.

### Console / comandos Agendados
- `routes/console.php` — apenas o comando `inspire` (exemplo Laravel). Os comandos de lembretes e relatórios foram definidos em classes de comando (kernel de console).

### Infraestrutura de suporte (Docker Compose, desenvolvimento)
- `docker-compose.yml`: `nginx` (porta 8080), `app` (PHP-FPM), `worker` (`queue:work redis --queue=notificacoes,default`), `scheduler` (`schedule:work`), `postgres:16`, `redis:7`, `s3` (MinIO mock).
- O entrypoint aguarda o Postgres e roda migrations + seed na primeira subida ([commit `eff7ee9`](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/commit/eff7ee9)).

## 4. Fluxo de requisição

### Requisição web (painel)
1. O navegador acessa o painel via nginx (porta 8080 no dev; balanceador na produção).
2. O middleware `IdentificarTenant` identifica o usuário logado, busca o `Tenant` e define o contexto de tenant (`TenantContext`).
3. O escopo global `TenantScope` filtra todas as consultas Eloquent por `tenant_id`.
4. A view Blade é renderizada no servidor e retornada.

### Requisição da API (app do paciente)
1. O app envia `POST /api/v1/auth/token` com credenciais + header `X-Clinica` (slug) para autenticação Sanctum.
2. O middleware ajusta o `search_path`/contexto de tenant antes do Sanctum.
3. Endpoints autenticados (`auth:sanctum` + `tenant`) acessam horários, agendamentos, marcação e cancelamento.

### Fluxo de lembrete
1. O `scheduler` roda `schedule:work` a cada minuto.
2. O comando `lembretes:enfileirar` seleciona agendamentos das próximas 24h sem lembrete e despacha um job `EnviarLembreteAgendamento` na fila `notificacoes` (Redis).
3. O `worker` consome a fila; o job tenta enviar por WhatsApp (Cloud API da Meta) e, em caso de falha ou se o paciente não aceita WhatsApp, cai para SMS (Twilio) via `CanalComFallback`.
4. Ao sucesso, grava `lembrete_enviado_em`.

Decisões relacionadas: fila Redis ([ADR-005](./docs/adrs/ADR-005-fila-redis-worker-lembretes.md)), interface de canais ([ADR-006](./docs/adrs/ADR-006-interface-canal-lembrete-sms.md)), WhatsApp principal ([ADR-013](./docs/adrs/ADR-013-whatsapp-canal-principal-sms-fallback.md)).

## 5. Modelo de dados

Banco único (schema `public`), PostgreSQL 16, com coluna `tenant_id` em todas as tabelas de clínica e escopo global Eloquent ([ADR-011](./docs/adrs/ADR-011-unificacao-multi-tenancy-tenant-id.md)).

Tabelas principais:
- `tenants` — clínicas (nome, slug, fuso horário).
- `users` — login da equipe da clínica (admin, recepção, profissional), pertencem a um tenant.
- `pacientes` — `cpf` (criptografado, cast `encrypted`), `cpf_hash` (HMAC-SHA256 para busca), `telefone`, `email`, `aceita_whatsapp`, `senha` (hashed).
- `profissionais`, `servicos` (com `duracao_minutos`), `disponibilidades`, `bloqueios`.
- `agendamentos` — `status` (agendado, confirmado, cancelado, faltou, realizado), `link_teleconsulta`, `convenio`, `notas_clinicas` (criptografado), `lembrete_enviado_em`.
- `anexos` — arquivo no S3, caminho, nome original, tipo, tamanho.
- `lista_espera` — pacientes aguardando vaga, com `avisado_em`.
- `personal_access_tokens` — tokens Sanctum do app do paciente.
- `jobs`, `failed_jobs` — filas.

Campos sensíveis criptografados ([ADR-010](./docs/adrs/ADR-010-criptografia-cpf-notas-clinicas.md)): `pacientes.cpf`, `agendamentos.notas_clinicas`. Busca por CPF via `cpf_hash`.

## 6. Interfaces públicas

- **Painel web (Blade)**: rotas sob `/agenda`, `/pacientes`, `/profissionais`, `/agendamentos`, `/anexos/{id}`, autenticado por sessão Laravel (Redis).
- **API REST `/api/v1`**: JSON, autenticada por Sanctum (token por dispositivo). Usada apenas pelo app do paciente (não versionada para v2 desde 2021; o app 3.0 continua em v1).
- **Download de anexo**: `GET /anexos/{id}` (painel) confere o login antes de entregar; URL pré-assinada do S3 com validade de 10 minutos.
- **Health check**: `GET /health` retorna `{"status":"ok"}`.
- **Webhooks/integrações externas**: WhatsApp Cloud API da Meta (POST para `/v18.0/{phone_number_id}/messages`), Twilio SMS API, SMTP (configurado como fallback/driver de log em dev).

## 7. Escalabilidade

- Duas instâncias da aplicação atrás de load balancer ([ADR-008](./docs/adrs/ADR-008-migracao-para-aws.md)).
- Sessões no Redis (compartilhadas entre instâncias) ([ADR-009](./docs/adrs/ADR-009-anexos-s3-sessoes-redis.md)).
- Anexos no S3 (não em disco local; funcionam com múltiplas instâncias).
- Fila Redis com worker dedicado; fila `notificacoes` separada da `default`.
- Scheduler em contêiner próprio.
- RDS permite escalar verticalmente; a unificação em schema único reduziu conexões e metadados (permitindo instância de RDS menor — efeito colateral, não motivo da escolha, [ADR-011]).

Limite conhecido: o escopo global de tenant é aplicado na aplicação; consultas SQL cruas (`DB::table`, `withoutGlobalScopes`) podem escapar ao isolamento. Mitigação: testes de isolamento entre clínicas e revisão obrigatória desses usos.

## 8. Segurança

- Autenticação da equipe: login e senha, sessão Laravel em Redis, papéis admin/recepção/profissional.
- Autenticação do app: Sanctum, token opaco por dispositivo, revogável (apagar a linha de `personal_access_tokens`).
- Isolamento de dados: escopo global `tenant_id` em todos os models de clínica ([ADR-011]).
- Criptografia em nível de campo: `cpf` e `notas_clinicas` com cast `encrypted`; `cpf_hash` (HMAC-SHA256) para busca; chave separada do banco ([ADR-010]).
- Anexos: bucket privado, role da aplicação com put/get apenas, URL pré-assinada expirável (10 min), arquivo nunca público ([ADR-009]).
- Senha de paciente: hashed (`senha` cast `hashed`).
- CSRF em rotas web; `TrustProxies` para rodar atrás do load balancer.
- Controle de acesso direto ao banco de produção (recomendação da DPO, `contexto/emails/2022-05-03-dpo-criptografia.md`).

Risco residual: sem separação física por schema (pós-ADR-011), um bug em consulta crua pode vazar dados entre clínicas.

## 9. Observabilidade

- **Sentry**: captura de erros (detectou o incidente de 12/04/2022 em 2 minutos); alerta quando o mesmo erro passa de 500 eventos em 5 minutos (ação do postmortem).
- **Logs**: mudanças de status de agendamento registradas pelo listener `RegistrarMudancaDeStatus`; falhas de envio de lembrete logadas por `CanalComFallback`; tempo por schema no `tenants:migrate` (ação do postmortem; o comando foi removido na unificação).
- **Health check**: endpoint `/health`.
- Não há registro de métricas de negócio (ex.: taxa de faltas) expostas via endpoint; essas vêm de relatórios gerados no painel.

## 10. Riscos

1. **Isolamento lógico apenas**: após a unificação (ADR-011), não há separação física de dados entre clínicas. Consultas que bypassem o escopo global (`DB::table`, `withoutGlobalScopes`) podem expor dados de outra clínica. Mitigação: testes de isolamento e revisão de código.
2. **Dependência de provedores externos**: WhatsApp Cloud API da Meta e Twilio SMS são pontos de falha externos; o fallback existe (WhatsApp → SMS) mas não há fallback para e-mail (removido em ADR-013).
3. **Chave de criptografia**: a chave `app.cpf_hash_key` e a chave de criptografia dos campos devem ficar separadas do banco; perda da chave inutiliza dados sensíveis.
4. **Versões do framework**: Laravel 10 / PHP 8.2 (ADR-012) requer manutenção de versões suportadas.
5. **Contrato da API v1**: não há v2 planejada; qualquer mudança quebrante forçaria atualização do app dos pacientes (não é possível forçar atualização de loja de apps).

ADRs vigentes referenciadas neste HLD:
- [ADR-001](./docs/adrs/ADR-001-monolito-laravel-blade.md) — monolito Laravel/Blade
- [ADR-005](./docs/adrs/ADR-005-fila-redis-worker-lembretes.md) — fila Redis para lembretes
- [ADR-006](./docs/adrs/ADR-006-interface-canal-lembrete-sms.md) — interface CanalLembrete
- [ADR-007](./docs/adrs/ADR-007-api-rest-sanctum.md) — API /api/v1 + Sanctum
- [ADR-008](./docs/adrs/ADR-008-migracao-para-aws.md) — migração AWS
- [ADR-009](./docs/adrs/ADR-009-anexos-s3-sessoes-redis.md) — S3 + sessões Redis
- [ADR-010](./docs/adrs/ADR-010-criptografia-cpf-notas-clinicas.md) — criptografia de campos
- [ADR-011](./docs/adrs/ADR-011-unificacao-multi-tenancy-tenant-id.md) — schema único + tenant_id
- [ADR-012](./docs/adrs/ADR-012-upgrade-laravel-10-php-8-2.md) — Laravel 10 + PHP 8.2
- [ADR-013](./docs/adrs/ADR-013-whatsapp-canal-principal-sms-fallback.md) — WhatsApp principal + SMS fallback
