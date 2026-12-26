# ADR-001: PostgreSQL como banco de dados

- **Status:** Accepted
- **Data:** 2019-04-01
- **Decisores:** Rafael Lima
- **Relações:** nenhuma declarada a partir desta ADR; a [ADR-003](ADR-003-um-schema-por-clinica.md) depende dela

## Contexto

O repositório nasce em 2019-04-01 com o Postgres já configurado: o commit `c5c258b` traz o serviço `postgres` no `docker-compose.yml` e `pgsql` como conexão padrão em `config/database.php`. No dia seguinte, a ata do kickoff trata o banco como dado: "Banco: Postgres (o Rafael já deixou configurado)". A escolha não passou por discussão registrada.

## Opções consideradas

- **PostgreSQL:** adotado.
- **Outras:** Needs Input. Nenhuma fonte cita outro banco.

## Decisão

Usar o PostgreSQL como banco relacional da Horalis.

## Consequências

### Positivas

- O recurso de schemas do Postgres foi a base do isolamento entre clínicas de 2019 a 2022 (`7a4da6a`).
- A escolha atravessou a mudança de hospedagem: em 2021 o banco passou a rodar no RDS, segundo o canal #arquitetura em 2021-06-07.

### Negativas

- O código passou a depender de comportamento próprio do banco. A consulta de lembretes usava o `now()` do Postgres, em UTC, e adiantou envios em 3 horas até a correção em `81c9949`.
- A versão precisa ser acompanhada pelo time: 11 no início (`c5c258b`), 13 (`ea99585`), 15 (`3962b4f`) e 16 (`c83bd4a`) no ambiente de desenvolvimento.

## Needs Input

- Por que Postgres.
- Quais outros bancos foram considerados, se algum foi.

## Evidências

- Commit: `c5c258b` (2019-04-01).
- Arquivos: `docker-compose.yml`, `config/database.php`.
- Rastro: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 2.
