# Mapeamento de decisões e evidências

Artefato intermediário: reúne as provas de cada candidata antes de escrever as ADRs. Não é uma ADR.

Convenções:

- **Data** é a do commit ou rastro que sustenta a decisão, não a de quando ela terminou de ser implementada.
- **Needs Input** marca o que as fontes não respondem. Não deve ser preenchido com suposição.
- **(inferência)** marca ligação feita na leitura, sem fonte que a declare.
- Siglas dos rastros:
  - `KICKOFF`: `contexto/atas/2019-04-02-kickoff-tecnico.md`
  - `TENANCY`: `contexto/atas/2022-05-20-reuniao-tenancy.md`
  - `DPO`: `contexto/emails/2022-05-03-dpo-criptografia.md`
  - `ARQ`: `contexto/slack/arquitetura.md`
  - `GERAL`: `contexto/slack/geral.md`
  - `DOC2019`: `docs/ARQUITETURA.md`
  - `POSTMORTEM`: `docs/postmortems/2022-04-12-deploy-travado.md`

## 1. Candidatas a ADR

| Nº | Decisão | Data | Status | Commits | Arquivos | Rastros |
|---|---|---|---|---|---|---|
| 001 | PostgreSQL como banco | 2019-04-01 | Accepted | `c5c258b` | `config/database.php`, `docker-compose.yml` | `KICKOFF` §2 |
| 002 | Monólito Laravel com telas em Blade | 2019-04-02 | Accepted | `c5c258b`, `92b00f0` | `composer.json`, `routes/web.php` | `KICKOFF` §2, `DOC2019` |
| 003 | Um schema por clínica | 2019-04-02 | Superseded | `3b304c1`, `7a4da6a`, `797ec44` | `app/Tenancy/GerenciadorSchemas.php`, `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Console/Commands/TenantsMigrate.php` (removidos) | `KICKOFF` §3, `DOC2019` |
| 004 | Lembretes em fila Redis com worker dedicado | 2020-02-12 | Accepted | `e4cf1d5`, `2fb26b9`, `d79772d`, `8142e75` | `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `docker-compose.yml` | `ARQ` 2020-02-11 e 12 |
| 005 | Canais de lembrete atrás da interface `CanalLembrete` | 2020-03-10 | Accepted | `850b301` | `app/Lembretes/CanalLembrete.php`, `app/Providers/AppServiceProvider.php` | `ARQ` 2020-03-10 |
| 006 | SMS pelo Twilio como canal de lembrete | 2020-03-10 | Accepted | `8aad430`, `ecca671` | `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php` | `ARQ` 2020-03-10 |
| 007 | API REST com versão na URL (`/api/v1`) | 2021-02-17 | Accepted | `e75f608`, `c1f87bc`, `5d1b376` | `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php` | `ARQ` 2021-02-17 |
| 008 | Sanctum, com um token opaco por dispositivo | 2021-02-17 | Accepted | `4381c6b`, `e75f608`, `9356b12` | `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php` | `ARQ` 2021-02-17 e 18 |
| 009 | Migração da VPS para a AWS | 2021-06-07 | Accepted | `69b2887`, `cad4e26` | `app/Http/Middleware/TrustProxies.php`, `scripts/deploy.sh` (removido) | `ARQ` 2021-06-07, `POSTMORTEM` |
| 010 | Anexos no S3 com URL pré-assinada | 2021-08-10 | Accepted | `72295a3`, `1eec607`, `220dd2e` | `app/Anexos/ArmazenamentoAnexos.php`, `config/filesystems.php` | `ARQ` 2021-08-10 |
| 011 | Sessão no Redis | 2021-08-10 | Accepted | `4e96d46` | `config/session.php`, `config/cache.php` | `ARQ` 2021-08-10 |
| 012 | Criptografia por campo, com hash para busca por CPF | 2022-05-04 | Accepted | `1be1d22`, `98ff77d`, `1896d92` | `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php` | `DPO`, `TENANCY` |
| 013 | Schema único com `tenant_id` e escopo global | 2022-05-20 | Accepted | `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `827b1b7` | `app/Tenancy/BelongsToTenant.php`, `app/Tenancy/TenantScope.php`, `app/Http/Middleware/IdentificarTenant.php` | `TENANCY`, `POSTMORTEM`, `DPO` |
| 014 | Evento de domínio para mudança de status do agendamento | 2022-10-04 | Accepted | `8aad4ed`, `9c5c3ab`, `3f24942` | `app/Events/AgendamentoStatusAlterado.php`, `app/Providers/EventServiceProvider.php` | nenhum |
| 015 | WhatsApp (Cloud API) como canal principal, com fallback para SMS | 2023-09-12 | Accepted | `174d1ba`, `e1dc55f`, `16d93d2` | `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php` | `GERAL` 2023-09-12 |

## 2. Porquê, alternativas e lacunas

| Nº | Motivo registrado | Alternativas registradas | Needs Input |
|---|---|---|---|
| 001 | Nenhum. A ata só diz que "o Rafael já deixou configurado" | Nenhuma | Por que Postgres; o que mais foi considerado |
| 002 | Time domina PHP/Laravel; prazo de três meses; telas simples | Node com SPA em React: sem experiência no time e curva de aprendizado | Nada essencial |
| 003 | Orientação do advogado (LGPD): consulta sem filtro não pode expor outra clínica | Banco único com `clinica_id`: risco de vazamento | Se o custo de migrar muitos schemas foi avaliado |
| 004 | Envio síncrono levou 14 min com cron de 10 min e duplicou lembretes | `withoutOverlapping` sozinho: atrasa os envios; fila em banco: polling e lock no Postgres; SQS: não estavam na AWS | Nada essencial |
| 005 | Deixar preparado para o WhatsApp; o job não deve chamar o Twilio direto | Chamar o Twilio direto no job; canal por clínica foi perguntado e ficou "por enquanto" um para todos | Nada essencial |
| 006 | Pacientes não leem e-mail; uma clínica mediu 22% de faltas em fevereiro | Só e-mail, com outro texto/horário; WhatsApp: burocrático na época | Se outros provedores de SMS foram comparados |
| 007 | App de loja não força atualização, então o contrato não pode quebrar; URL é mais fácil de ver no log e rotear | Versão no header | Por que o GraphQL previsto no `DOC2019` foi abandonado |
| 008 | Revogar é apagar a linha; pacote oficial do Laravel | JWT com `tymon/jwt-auth`, com blacklist ou token curto e refresh | Se a ausência de expiração (`config/sanctum.php`) foi deliberada |
| 009 | Nenhum. O rastro só registra a conclusão | Nenhuma | Por que sair da VPS; por que AWS; quais alternativas; quando foi decidido |
| 010 | Com duas instâncias, anexo em disco local dava 404 | Nenhuma | Alternativas ao S3; critério da validade da URL ("poucos minutos" no Slack, 10 no código) |
| 011 | Sessão em arquivo deslogava ao trocar de instância; o Redis já existia | Nenhuma | Alternativas; por que o cache padrão mudou para Redis no mesmo commit |
| 012 | Recomendação da DPO como condição para unificar as bases | Só criptografia em repouso: não protege contra consultas; criptografar depois de unificar: não recomendado | Se há plano de rotação das chaves |
| 013 | `tenants:migrate` levou 5h30 em 380 schemas, com estado misto no deploy | Migrations em paralelo; um banco por clínica; RLS | Nada essencial |
| 014 | Nenhum | Nenhuma | Por que eventos; o que foi considerado no lugar; por que os listeners são síncronos |
| 015 | No piloto de 40 clínicas, faltas caíram de 18% para 11%; SMS é caro e menos lido | Continuar só com SMS; BSP: custo extra e mais um intermediário com dados de paciente | Quando a escolha foi feita, já que o anúncio é posterior ao piloto |

## 3. Divergências entre as fontes

| Nº | Divergência | Fonte a adotar |
|---|---|---|
| 013 | Em `GERAL` 2023-10-17, Helena diz que a unificação foi para economizar no RDS e Thiago concorda que a conta caiu. A ata `TENANCY` diz que a economia "não foi motivo da escolha" | `TENANCY`: escrita no dia da decisão, com os participantes e coerente com o `POSTMORTEM`. A economia entra como consequência |
| 013 | A ata prevê jobs com `tenant_id` no payload; `app/Jobs/EnviarLembreteAgendamento.php` leva só `agendamentoId` | O código, para descrever o estado atual |
| 008 | `ARQ` 2021-02-18 descreve o header `X-Clinica`; `9356b12` passou a identificar a clínica pelo dono do token | O código, para o estado atual; o Slack, para o desenho original |
| 015 | O anúncio cita piloto em julho e agosto de 2023; os commits do canal são de setembro | Sem resolução nas fontes: registrar as duas datas |

## 4. Relações

| De | Relação | Para | Base |
|---|---|---|---|
| 003 | depends on | 001 | Usa schemas e `search_path` do Postgres |
| 003 | superseded by | 013 | `TENANCY`, `827b1b7` |
| 013 | supersedes | 003 | Par da linha acima |
| 005 | relates to | 004 | O job da fila envia pelo canal |
| 006 | depends on | 005 | O SMS é uma implementação da interface |
| 007 | relates to | 002 | `ARQ`: a API "mora no mesmo monolito" |
| 008 | depends on | 007 | Autentica a API |
| 009 | relates to | 004 | `ARQ` 2020-02-12: SQS seria revisto se fossem para a AWS |
| 010 | depends on | 009 | Bucket e role na AWS (inferência) |
| 011 | depends on | 009 | `ARQ`: usa o Redis do ElastiCache |
| 011 | relates to | 010 | Mesmo incidente das duas instâncias |
| 013 | depends on | 012 | `TENANCY` e `DPO`: unificar só depois da criptografia |
| 015 | depends on | 005 | Nova implementação da interface |
| 015 | amends | 006 | O SMS passa de canal principal a fallback |
| 006 | amended by | 015 | Par da linha acima |

## 5. Avaliadas e descartadas (regra dos 3 Es)

| Candidata | Evidência | Por que não é ADR |
|---|---|---|
| Busca com Scout e Meilisearch | `a08461f`, `0494bd3`, `8629f57`; revertidos em `a9de541`, `307e564`, `c99efbb`; `GERAL` 2023-05-09 e 2023-06-06 | Não é estável: teste de duas semanas, revertido |
| Troca do php-cs-fixer pelo Pint | `d179407`, `97ab0bf` | Não é estrutural: só formatação |
| Ajuste de timeout, tries e backoff | `83763e2`; `ARQ` 2024-03-12 | Não é estrutural: calibração da decisão 004 |
| Correção dos lembretes 3h adiantados | `81c9949`; `GERAL` 2022-11-08 | Não é estrutural: correção de defeito |
| Upgrades de Laravel e PHP | `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9` | Não é estrutural: manutenção da decisão 002 |
| Scheduler em contêiner próprio | `d93c79b` | Não é evidente: nenhum rastro o trata como escolha. Aparece no HLD e no C2 |
| Remoção do canal de e-mail | `5b4aca3` | Não é estrutural: remove uma implementação que já estava fora da configuração. Motivo desconhecido |
| Serviço de disponibilidade | `e3b2252`, `8cd4f7d` | Não é estrutural: refatoração interna |
| GraphQL e microsserviço de agenda | `DOC2019`, "Próximos passos" | Não é estável: planos sem nenhum commit que os implemente |

## 6. Pontos a decidir antes de escrever

1. **005 e 006 separadas ou juntas.** Foram decididas na mesma conversa. Estão separadas porque uma é estrutura de código e a outra é canal e fornecedor.
2. **Manter ou não a 014.** É a mais fraca: sem rastro, com um único evento e dois listeners. Se sair, a 015 vira 014.
3. **Data da 009.** A migração terminou em 2021-06-04, segundo a mensagem de 2021-06-07. Foi adotada a data da mensagem, porque precisa coincidir com a de uma fonte citada.
