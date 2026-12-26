# ADR-011: Sessão no Redis

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima
- **Relações:**
  - depends on [ADR-004](ADR-004-lembretes-em-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-010](ADR-010-anexos-no-s3-com-url-pre-assinada.md)

## Contexto

A sessão do painel ficava em arquivo, no disco de cada servidor. Com duas instâncias atrás do balanceador, quem trocava de instância era deslogado.

## Opções consideradas

- **Redis:** adotada. A aplicação já tinha a conexão, criada para a fila, e a produção já tinha o ElastiCache.
- **Outras:** Needs Input. Nenhuma alternativa foi discutida no canal.

## Decisão

Guardar a sessão no Redis, com `SESSION_DRIVER=redis`, usando a conexão existente.

O mesmo commit também mudou o cache padrão de arquivo para Redis. O Slack não menciona essa parte.

## Consequências

### Positivas

- A sessão não depende mais da instância que atende a requisição; as duas voltaram em 2021-08-18.
- Nenhum serviço novo foi necessário.

### Negativas

- O mesmo Redis passou a sustentar fila, sessão e cache, como mostram `config/queue.php`, `config/session.php` e `config/cache.php`.

## Needs Input

- Se outras formas de guardar a sessão foram consideradas.
- Por que o cache padrão mudou no mesmo commit.

## Evidências

- Commits: `4e96d46` (2021-08-17); `2fb26b9`, que criou o uso do Redis pela aplicação.
- Arquivos: `config/session.php`, `config/cache.php`, `.env.example`.
- Rastro: `contexto/slack/arquitetura.md`, 2021-08-10 a 2021-08-18.
