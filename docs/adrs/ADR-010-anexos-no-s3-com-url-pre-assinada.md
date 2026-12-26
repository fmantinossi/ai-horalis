# ADR-010: Anexos no S3 com URL pré-assinada

- **Status:** Accepted
- **Data:** 2021-08-10
- **Decisores:** Rafael Lima
- **Relações:**
  - depends on [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)
  - relates to [ADR-011](ADR-011-sessao-no-redis.md)

## Contexto

Os anexos ficavam no disco local do servidor. No dia seguinte à entrada da segunda instância atrás do balanceador, exames enviados pela manhã passaram a dar 404 de forma intermitente: o upload caía numa instância e o download na outra. A segunda instância foi retirada até a correção.

## Opções consideradas

- **S3 com download por URL pré-assinada:** adotada.
- **Outras:** Needs Input. Nenhuma alternativa foi discutida no canal; voltar a uma instância foi só o paliativo.

## Decisão

Guardar os anexos num bucket S3 e entregar o download por URL pré-assinada, que expira em poucos minutos. O arquivo nunca fica público: o bucket bloqueia acesso público, tem criptografia, e a role da aplicação só faz put e get nele.

## Consequências

### Positivas

- As duas instâncias voltaram ao balanceador em 2021-08-18, com upload e download testados entre elas.
- O download vai direto ao armazenamento; a aplicação confere o acesso e redireciona.

### Negativas

- Foi preciso copiar cerca de 41 mil arquivos com um comando próprio (`220dd2e`), removido depois de usado (`d7a7363`).
- O ambiente de desenvolvimento ganhou um serviço que simula o S3 (`72295a3`).

## Needs Input

- Se houve alternativa ao S3.
- O critério da validade da URL. O Slack diz "poucos minutos"; o código usa 10.

## Evidências

- Commits: `72295a3` (2021-08-10), `1eec607` (2021-08-11), `220dd2e` (2021-08-12), `d7a7363`.
- Arquivos: `app/Anexos/ArmazenamentoAnexos.php`, `app/Http/Controllers/AnexoController.php`, `config/filesystems.php`, `docker-compose.yml`.
- Rastro: `contexto/slack/arquitetura.md`, 2021-08-10 a 2021-08-19.
