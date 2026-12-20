# ADR-008: Migração da VPS para AWS (RDS, ElastiCache, load balancer, duas instâncias)

## Status
Accepted

## Data
2021-06-15

## Contexto
A aplicação rodava em uma única VPS com nginx, PHP-FPM, PostgreSQL e cron no mesmo servidor. O Thiago Fonseca começou a cuidar de infra em 07/06/2021. A migração para a AWS foi concluída na semana de 07/06/2021; a VPS desligou em 30/06/2021.

## Opções consideradas

1. **AWS: RDS (Postgres gerenciado), ElastiCache (Redis), duas instâncias da aplicação atrás de load balancer, worker em contêiner próprio** (escolhido)
   - Banco gerenciado com backup e failover.
   - Redis gerenciado para fila e sessões.
   - Duas instâncias da aplicação para alta disponibilidade.
   - Scheduler em contêiner próprio.

2. **Permanecer na VPS única** (descartada)
   - Ponto único de falha; o disco estava em 85% em 2020; não há escalabilidade horizontal.

## Decisão
Migrar a infraestrutura da VPS para a AWS: RDS (PostgreSQL), ElastiCache (Redis), duas instâncias da aplicação Laravel atrás de um balanceador de carga, worker em contêiner dedicado, scheduler em contêiner próprio.

## Consequências

### Positivas
- Alta disponibilidade: duas instâncias atrás do load balancer.
- Banco gerenciado (RDS) com backup.
- Redis gerenciado (ElastiCache) usado para fila e sessões.
- O custo de infra caiu depois da unificação do banco (relatado por Thiago em 17/10/2023).

### Negativas
- Novos componentes a gerenciar: load balancer, RDS, ElastiCache, IAM roles.
- Sessões e anexos estavam em disco local; com duas instâncias, anexos subiam numa instância e download na outra (404 intermitente) e sessões se perdiam (deslogados do nada) — resolvido na ADR-009.

## Relações
- Relates to: ADR-009 (anexos S3 e sessões Redis são consequências de ter duas instâncias)
- Relates to: ADR-002 (o banco na AWS continua com schema por clínica até a unificação na ADR-011)

## Evidências
- Commit: `d93c79b` (2021-06-15) — "feat(infra): scheduler em contêiner próprio"
- Commit: `69b2887` (2021-06-xx) — "chore: configuração para rodar atrás do load balancer"
- Commit: `3f8c39d` (2021-06-xx) — "feat: rota de health check"
- Arquivo: `docker-compose.yml` (serviços `app`, `worker`, `scheduler`, `postgres`, `redis`, `s3`)
- Rastro: `contexto/slack/arquitetura.md` — [2021-06-07] "a migração da VPS pra AWS terminou na sexta. RDS, ElastiCache, aplicação e worker rodando lá. a VPS desliga dia 30".

## Needs Input
Não há registro escrito da decisão de usar exatamente duas instâncias (não três, não uma) nem do tipo de instância do RDS.
