# Decisões arquiteturais da Horalis

Porta de entrada das ADRs, de 2019 a 2025. Cada uma foi reconstruída a partir do código, do histórico do git e dos rastros. O que as fontes não respondem está marcado como Needs Input dentro da própria ADR.

## Linha do tempo

| ADR | Título | Status | Data |
|---|---|---|---|
| [001](ADR-001-postgresql-como-banco-de-dados.md) | PostgreSQL como banco de dados | Accepted | 2019-04-01 |
| [002](ADR-002-monolito-laravel-com-telas-em-blade.md) | Monólito Laravel com telas em Blade | Accepted | 2019-04-02 |
| [003](ADR-003-um-schema-por-clinica.md) | Um schema de banco por clínica | Superseded | 2019-04-02 |
| [004](ADR-004-lembretes-em-fila-redis-com-worker-dedicado.md) | Lembretes em fila Redis com worker dedicado | Accepted | 2020-02-12 |
| [005](ADR-005-interface-de-canal-para-lembretes.md) | Interface de canal para os lembretes | Accepted | 2020-03-10 |
| [006](ADR-006-sms-pelo-twilio-nos-lembretes.md) | SMS pelo Twilio nos lembretes | Accepted | 2020-03-10 |
| [007](ADR-007-api-rest-com-versao-na-url.md) | API REST com versão na URL | Accepted | 2021-02-17 |
| [008](ADR-008-sanctum-com-token-opaco-na-api.md) | Sanctum com token opaco na API | Accepted | 2021-02-17 |
| [009](ADR-009-migracao-da-vps-para-a-aws.md) | Migração da VPS para a AWS | Accepted | 2021-06-07 |
| [010](ADR-010-anexos-no-s3-com-url-pre-assinada.md) | Anexos no S3 com URL pré-assinada | Accepted | 2021-08-10 |
| [011](ADR-011-sessao-no-redis.md) | Sessão no Redis | Accepted | 2021-08-10 |
| [012](ADR-012-criptografia-por-campo-com-hash-de-cpf.md) | Criptografia por campo, com hash para a busca por CPF | Accepted | 2022-05-04 |
| [013](ADR-013-schema-unico-com-tenant-id.md) | Schema único com tenant_id e escopo global | Accepted | 2022-05-20 |
| [014](ADR-014-evento-de-dominio-para-status-do-agendamento.md) | Evento de domínio para a mudança de status do agendamento | Accepted | 2022-10-04 |
| [015](ADR-015-whatsapp-como-canal-principal-com-fallback-para-sms.md) | WhatsApp como canal principal, com fallback para SMS | Accepted | 2023-09-12 |

Nenhuma decisão de 2024 ou 2025 passou na regra dos 3 Es. Os commits desse período são manutenção, correções, testes e evolução de funcionalidades.

## Relações

As setas usam os termos dos metadados. Pares recíprocos, como supersedes e superseded by, aparecem uma vez só.

```mermaid
flowchart LR
    A001["001 PostgreSQL"]
    A002["002 Monólito Laravel e Blade"]
    A003["003 Schema por clínica (Superseded)"]
    A004["004 Fila Redis e worker"]
    A005["005 Interface de canal"]
    A006["006 SMS pelo Twilio"]
    A007["007 API REST v1"]
    A008["008 Sanctum"]
    A009["009 Migração para a AWS"]
    A010["010 Anexos no S3"]
    A011["011 Sessão no Redis"]
    A012["012 Criptografia por campo"]
    A013["013 Schema único com tenant_id"]
    A014["014 Evento de status"]
    A015["015 WhatsApp com fallback"]

    A003 -->|depends on| A001
    A013 ==>|supersedes| A003
    A013 -->|depends on| A012
    A013 -->|amends| A008
    A008 -->|depends on| A007
    A007 -.->|relates to| A002
    A005 -.->|relates to| A004
    A006 -->|depends on| A005
    A015 -->|depends on| A005
    A015 -->|amends| A005
    A015 -->|amends| A006
    A009 -.->|relates to| A004
    A010 -->|depends on| A009
    A011 -->|depends on| A004
    A011 -.->|relates to| A009
    A011 -.->|relates to| A010

    classDef superseded fill:#eeeeee,stroke:#888888,color:#555555,stroke-dasharray:4
    class A003 superseded
```

## Avaliadas e descartadas

Pela regra dos 3 Es, uma decisão pede ADR quando é estrutural, evidente e estável. Estes candidatos falham em pelo menos um critério.

| Candidato | Evidência | Por que ficou de fora |
|---|---|---|
| Busca de pacientes com Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57`; revertidos em `a9de541`, `307e564`, `c99efbb`; `contexto/slack/geral.md`, 2023-05-09 e 2023-06-06 | **Não é estável.** Era um teste de duas semanas, revertido porque não compensou |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf`; `contexto/slack/geral.md`, 2023-01-10 | **Não é estrutural.** Só muda a formatação do código |
| Ajuste de timeout, tries e backoff dos jobs | `83763e2`; `contexto/slack/arquitetura.md`, 2024-03-12 | **Não é estrutural.** Calibra a fila da ADR-004 sem mudar o desenho |
| Correção dos lembretes 3 horas adiantados | `81c9949`; `contexto/slack/geral.md`, 2022-11-08 | **Não é estrutural.** É a correção de um defeito |
| Upgrades de Laravel e PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | **Não é estrutural.** Manutenção da stack da ADR-002 |
| Upgrades de Postgres e Redis | `ea99585`, `3962b4f`, `c83bd4a` | **Não é estrutural.** Manutenção de componentes já escolhidos |
| Sentry para erros | `2bc64ae`, `4e03756` | **Não é estrutural.** Integração por pacote e um gancho em `app/Exceptions/Handler.php`; a organização do sistema não muda. Aparece no HLD e no C4 |
| Scheduler em contêiner próprio | `d93c79b` | **Não é evidente.** Nenhum rastro o trata como escolha; o mesmo agendamento só mudou de lugar. Aparece no HLD e no C2 |
| Remoção do canal de e-mail | `5b4aca3` | **Não é estrutural.** Apaga uma classe que `16d93d2` já tinha deixado sem uso. O motivo não está nas fontes |
| Serviço de disponibilidade | `e3b2252`, `8cd4f7d` | **Não é estrutural.** Refatoração interna, sem efeito fora do código |
| GraphQL e microsserviço de agenda | `docs/ARQUITETURA.md`, "Próximos passos" | **Não é estável.** Planos de 2019 que nenhum commit implementou |

## Artefatos intermediários

- [mapeamento.md](mapeamento.md): primeiro levantamento.
- [analise.md](analise.md): segunda análise, com os prompts e as diferenças em relação ao primeiro.
