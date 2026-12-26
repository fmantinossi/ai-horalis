# ADR-013: Schema único com tenant_id e escopo global

- **Status:** Accepted
- **Data:** 2022-05-20
- **Decisores:** Rafael Lima, Juliana Prado, Marcos Teixeira, Thiago Fonseca, Beatriz Nogueira
- **Relações:**
  - supersedes [ADR-003](ADR-003-um-schema-por-clinica.md)
  - amends [ADR-008](ADR-008-sanctum-com-token-opaco-na-api.md)
  - depends on [ADR-012](ADR-012-criptografia-por-campo-com-hash-de-cpf.md)

## Contexto

Em 2022-04-12, o `tenants:migrate` levou cerca de 5h30 para passar por 380 schemas, com o código novo já no ar. As clínicas ainda não migradas receberam erro 500 no painel e no app. A reunião buscava resolver dois problemas: o tempo de migration que cresce com o número de clínicas e o estado misto durante o deploy.

## Opções consideradas

- **Manter os schemas e migrar em paralelo:** um protótipo estimou perto de 50 minutos. Descartada: só reduz o tempo, e o estado misto continua.
- **Um banco por clínica:** descartada. Piora a migração e a gestão de conexões.
- **Schema único com Row Level Security:** descartada. Com conexões reaproveitadas, uma requisição poderia herdar a clínica da anterior, e ninguém do time dominava RLS.
- **Schema único com coluna `tenant_id` e escopo global na aplicação:** escolhida.

## Decisão

Unir as tabelas das clínicas num schema só, com `tenant_id`. A trait `BelongsToTenant` aplica o filtro global e preenche a coluna na criação; um middleware define a clínica pelo usuário ou pelo dono do token. O `tenants:migrate` deixa de existir. A mudança só começaria com a criptografia da ADR-012 em produção.

### Divergência entre as fontes

- **Motivo.** Em 2023-10-17, no canal #geral, Helena diz que a unificação "foi pra economizar no RDS", e Thiago confirma que a conta caiu. A ata da decisão diz que a possível economia "não foi motivo da escolha", porque o motivo é o deploy. Esta ADR adota a ata: foi escrita no dia, com os envolvidos presentes, e bate com o postmortem que originou a reunião. Thiago confirma a queda do custo, não o motivo. A economia entra como consequência.
- **Jobs.** A ata prevê `tenant_id` no payload dos jobs. O job no HEAD leva só o id do agendamento e obtém a clínica por ele.

## Consequências

### Positivas

- Uma migration roda uma vez, qualquer que seja o número de clínicas, e o estado misto acaba.
- O custo de infraestrutura caiu, segundo Thiago em 2023-10-17.
- A migração terminou com as contagens batendo em todas as tabelas (2022-06-27).

### Negativas

- A separação física acaba. Uma consulta fora do escopo global pode trazer dados de outra clínica; a ata prevê testes de isolamento (`f61f605`) e revisão obrigatória desses casos.
- Os tokens do app não foram copiados, e os pacientes precisaram entrar de novo (`f60eb60`).
- A reescrita do comando de lembretes trouxe o erro de fuso que adiantou envios em 3 horas, corrigido em `81c9949`.

## Needs Input

- Nada essencial sobre o motivo ou as alternativas.
- Por que o payload dos jobs ficou diferente do previsto na ata.

## Evidências

- Commits: `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605`, `827b1b7`, `9356b12` (junho e julho de 2022).
- Arquivos: `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`; `app/Console/Commands/UnificarSchemas.php`, removido.
- Rastros: `contexto/atas/2022-05-20-reuniao-tenancy.md` (2022-05-20); `docs/postmortems/2022-04-12-deploy-travado.md`; `contexto/emails/2022-05-03-dpo-criptografia.md`; `contexto/slack/arquitetura.md`, 2022-06-27; `contexto/slack/geral.md`, 2022-11-08 e 2023-10-17.
