# ADR-009: Migração da VPS para a AWS

- **Status:** Accepted
- **Data:** 2021-06-07
- **Decisores:** Needs Input (o anúncio é de Rafael Lima)
- **Relações:**
  - relates to [ADR-004](ADR-004-lembretes-em-fila-redis-com-worker-dedicado.md)
  - relates to [ADR-011](ADR-011-sessao-no-redis.md)

## Contexto

Desde 2019 a produção rodava numa única VPS, com nginx, PHP-FPM, Postgres e cron no mesmo servidor. As fontes mostram o banco apertado à tarde (2020-02-12) e o disco em 85% (2020-05-06), mas nenhuma liga esses fatos à mudança.

A discussão que levou à migração não foi preservada. O primeiro sinal no repositório é `69b2887`, de 2021-05-11, que prepara a aplicação para rodar atrás de um balanceador.

## Opções consideradas

- **AWS, com RDS e ElastiCache:** adotada.
- **Outras:** Needs Input. Nenhuma fonte registra alternativas.

## Decisão

Hospedar a produção na AWS: banco no RDS, Redis no ElastiCache, aplicação e worker também lá. A data desta ADR é a da mensagem que registra a conclusão, não a da escolha, que as fontes não informam.

## Consequências

### Positivas

- Em 2021-08-09 foi possível subir uma segunda instância da aplicação atrás do balanceador.
- O banco e o Redis passaram a ser gerenciados, com criptografia de disco no banco (e-mail da DPO, 2022-05-03).

### Negativas

- Com mais de uma instância, o que ficava no disco local quebrou: anexos deram 404 e sessões caíram. O problema foi tratado nas ADRs 010 e 011.
- O limite de conexões do RDS virou preocupação (ata de 2022-05-20).
- A configuração da infraestrutura e a pipeline de deploy não estão neste repositório; o script da VPS saiu em `cad4e26`.

## Needs Input

- Por que sair da VPS e por que a AWS.
- Quais alternativas foram avaliadas.
- Quando e por quem a decisão foi tomada.
- Em qual serviço de computação a aplicação e o worker rodam.

## Evidências

- Commits: `69b2887` (2021-05-11), `cad4e26` (2021-06-08).
- Arquivos: `app/Http/Middleware/TrustProxies.php`; `scripts/deploy.sh` e `scripts/crontab`, removidos.
- Rastros: `contexto/slack/arquitetura.md`, 2020-02-12, 2020-05-06, 2021-06-07 e 2021-08-10; `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/atas/2022-05-20-reuniao-tenancy.md`.
