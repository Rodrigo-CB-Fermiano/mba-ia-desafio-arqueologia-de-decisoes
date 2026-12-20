# ADR-009: Anexos no S3 com URL pré-assinada e sessões no Redis

## Status
Accepted

## Data
2021-08-17

## Contexto
Depois da migração para AWS com duas instâncias atrás do load balancer (ADR-008), surgiram dois problemas: (1) anexos enviados por uma instância davam 404 ao serem baixados pela outra (`storage/app/anexos` é disco local); (2) usuários eram deslogados do nada (sessão em arquivo em `storage/framework/sessions`, não compartilhada entre instâncias). Ambos relatados em 10/08/2021.

## Opções consideradas

1. **Anexos no S3 com download por URL pré-assinada (`temporaryUrl`), expirando em poucos minutos; arquivo nunca fica público** (escolhido)
   - Bucket com bloqueio de acesso público e criptografia; role da aplicação com put/get apenas no bucket.
   - Comando `anexos:migrar-para-s3` copia os arquivos existentes de `storage/app/anexos` para o S3.
   - Disco `s3` (MinIO no compose de dev) para desenvolvimento local.

2. **Sessão no Redis** (escolhido, no mesmo movimento)
   - Usar a conexão Redis já existente (ElastiCache): `SESSION_DRIVER=redis`.
   - Sessão compartilhada entre instâncias.

3. **Sistema de arquivos compartilhado (NFS/EFS)** (não adotado)
   - Não foi mencionado como opção; o S3 foi escolhido diretamente para anexos.

## Decisão
Mover anexos para o S3 (disco `s3` no `config/filesystems.php`), download via URL pré-assinada de 10 minutos (`ArmazenamentoAnexos::VALIDADE_MINUTOS = 10`), bucket privado com criptografia e role restrita. Mover sessões para o Redis (`SESSION_DRIVER=redis`). Criar comando `anexos:migrar-para-s3` para copiar os ~41 mil arquivos existentes.

## Consequências

### Positivas
- Upload em uma instância e download em outra funcionam (testado em 18/08/2021).
- Usuários não são mais deslogados ao trocar de instância.
- Duas instâncias de volta atrás do load balancer em 18/08/2021.
- Arquivos locais de `storage/app/anexos` apagados após conferência das contagens (19/08/2021).

### Negativas
- O download depende de gerar URL pré-assinada a cada requisição.
- Novo componente externo (S3/MinIO) a configurar em cada ambiente.

## Relações
- Relates to: ADR-008 (possibilitado por ter duas instâncias na AWS)
- Relates to: ADR-011 (o armazenamento de anexos já não depende de schema; usa `tenant_id`)

## Evidências
- Commit: `1eec607` (2021-08-11) — "feat: anexos no s3 com url temporária"
- Commit: `4e96d46` (2021-08-17) — "feat: sessões no redis"
- Commit: `220dd2e` (2021-08-xx) — "chore: comando para migrar anexos locais para o s3"
- Arquivo: `app/Anexos/ArmazenamentoAnexos.php` (disco `s3`, URL temporária de 10 minutos)
- Arquivo: `config/filesystems.php` (disco `s3` configurado)
- Arquivo: `config/session.php` (`driver => env('SESSION_DRIVER', 'redis')`)
- Rastro: `contexto/slack/arquitetura.md` — [2021-08-10 a 2021-08-19] relato dos problemas, decisão de S3 + Redis, execução da migração.

## Needs Input
Não há registro escrito da decisão de escolher 10 minutos de validade para a URL pré-assinada (definido como constante no código).
