# ADR-007: API REST versionada `/api/v1` com autenticação Sanctum

## Status
Accepted

## Data
2021-03-02

## Contexto
O escopo do app do paciente foi fechado: ver horários livres, marcar, ver agendamentos e cancelar. O app é um cliente móvel que não pode ser forçado a atualizar (paciente pode ficar meses com a versão velha instalada), então o contrato da API não pode ser quebrado. Até então, tudo era Blade; a API morava em `routes/api.php` mas sem versionamento nem autenticação de token.

## Opções consideradas

1. **REST com versão na URL, `/api/v1/...`** (escolhida)
   - Fácil de enxergar no log e de rotear.
   - No app, é só a base URL.
   - Se mudar muito, vira `/api/v2` e a v1 continua viva até o pessoal atualizar.

2. **Versão no header** (descartada)
   - Seria mais "correto" do ponto de vista REST, mas menos visível nos logs e mais complexo no cliente móvel.

## Decisão
API REST com versão na URL (`/api/v1`), no mesmo monólito em `routes/api.php`. Autenticação com Laravel Sanctum (token opaco guardado no banco, revogar é apagar a linha), um token por dispositivo. Endpoints: `POST /api/v1/auth/token`, `GET/POST/DELETE /api/v1/agendamentos`, `GET /api/v1/horarios`.

## Consequências

### Positivas
- Contrato estável: o app 3.0 continua usando `/api/v1` sem precisar de v2 (agosto de 2023).
- Sanctum é oficial do Laravel, menos uma dependência de terceiro (não usaram `tymon/jwt-auth`).
- Token revogável: paciente perde o celular ou clínica bloqueia o paciente, basta apagar a linha em `personal_access_tokens`.

### Negativas
- A tabela `personal_access_tokens` fica no schema da clínica; o paciente loga antes de a gente saber a clínica, então o app manda o slug da clínica no login e no header `X-Clinica`, e o middleware ajusta o `search_path` antes do Sanctum (complexidade adicional).

## Relações
- Relates to: ADR-001 (mesmo monólito, API não é um serviço separado)
- Relates to: ADR-011 (a API também identifica o tenant pelo dono do token, commit `9356b12`)

## Evidências
- Commit: `4381c6b` (2021-03-02) — "feat(api): instala sanctum"
- Arquivo: `routes/api.php` (rotas da API v1 com middleware `auth:sanctum` e `tenant`)
- Arquivo: `app/Http/Controllers/Api/V1/` (controladores da API v1)
- Rastro: `contexto/slack/arquitetura.md` — [2021-02-17 a 2021-02-22] discussão da API, versionamento na URL, Sanctum vs JWT; [2021-03-24] "/api/v1 em produção. app enviado pras lojas".

## Needs Input
Não há registro escrito do motivo exato de escolher "um token por dispositivo" em vez de um token por usuário (a decisão foi feita na conversa do Slack).
