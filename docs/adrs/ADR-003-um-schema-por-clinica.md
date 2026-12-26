# ADR-003: Um schema de banco por clínica

- **Status:** Superseded
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado
- **Relações:**
  - superseded by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-001](ADR-001-postgresql-como-banco-de-dados.md)

## Contexto

O sistema guardaria dados de saúde, sensíveis para a LGPD. O advogado da empresa recomendou isolar os dados de cada clínica da forma mais forte que fosse viável, para que um erro de programação não expusesse pacientes de uma clínica a outra.

## Opções consideradas

- **Um schema por clínica:** uma consulta esquecida não enxerga outra clínica.
- **Banco único com coluna `clinica_id`:** descartada pelo risco de vazamento; basta uma consulta sem o filtro.

## Decisão

Dar a cada clínica um schema `clinica_<slug>` com as mesmas tabelas. Um middleware identificava a clínica pelo usuário logado e trocava o `search_path`. As migrations das clínicas rodavam em todos os schemas pelo comando `tenants:migrate`.

### Divergência entre as fontes

O `docs/ARQUITETURA.md` apresenta o isolamento por schema como a orientação do advogado. A ata diz que ele pediu isolamento forte e que o schema por clínica foi decidido na reunião. Esta ADR adota a ata, escrita no dia por quem participou e mais detalhada; o documento é de meses depois.

## Consequências

### Positivas

- Separação entre clínicas garantida pelo banco, e não por filtro em cada consulta.

### Negativas

- Foi preciso criar ferramentas próprias: comando de migration (`797ec44`) e de criação de clínica (`47031f4`).
- O tempo de migration cresceu com o número de clínicas. Em 2022-04-12, passar por 380 schemas levou cerca de 5h30, com parte das clínicas em erro 500 durante o deploy.
- Toda migration de tabela da clínica precisava ir para uma pasta própria; na pasta comum, a tela quebrava.

## Needs Input

- Se o custo de migrar muitos schemas foi avaliado em 2019. A ata só registra que seria preciso um jeito de rodar as migrations em todos.

## Evidências

- Commits: `3b304c1`, `7a4da6a`, `797ec44`, `47031f4` (implementação, maio de 2019); `827b1b7` (remoção, 2022-06-28).
- Arquivos, hoje removidos: `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seção 3 (2019-04-02); `docs/ARQUITETURA.md`; `docs/postmortems/2022-04-12-deploy-travado.md`.
