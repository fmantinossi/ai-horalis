# HLD da Horalis

Retrato do sistema no HEAD do repositório (commit de base `683762f`), conferido no código. O que só existe em produção vem dos rastros, com a data. O `docs/ARQUITETURA.md` descreve o sistema de 2019 e não serve como referência do estado atual.

Diagramas: [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml) e [C3](c4/horalis-c3.puml). Decisões: [índice das ADRs](adrs/README.md).

## 1. Objetivo técnico

Permitir que clínicas gerenciem a agenda num painel web, que pacientes marquem consultas por um app e que os lembretes saiam sozinhos. O sistema atende muitas clínicas numa instalação só e precisa manter os dados de cada uma isolados. Em fevereiro de 2025 eram 900 clínicas ativas (`contexto/slack/geral.md`).

## 2. Arquitetura geral

Um monólito em Laravel 10 e PHP 8.2 entrega o painel em Blade e a API do app ([ADR-002](adrs/ADR-002-monolito-laravel-com-telas-em-blade.md)). A mesma imagem roda em três containers: aplicação, worker e scheduler. Os dados ficam no PostgreSQL ([ADR-001](adrs/ADR-001-postgresql-como-banco-de-dados.md)), em tabelas compartilhadas e separadas por `tenant_id` ([ADR-013](adrs/ADR-013-schema-unico-com-tenant-id.md)).

**Desenvolvimento:** `docker-compose.yml`, com os sete containers da seção 3.

**Produção:** roda na AWS ([ADR-009](adrs/ADR-009-migracao-da-vps-para-a-aws.md)). Em abril de 2022 eram RDS, ElastiCache, um worker e duas instâncias da aplicação atrás de um balanceador (`docs/postmortems/2022-04-12-deploy-travado.md`). O repositório não tem a configuração da infraestrutura nem a pipeline, então não dá para confirmar o número atual de instâncias.

## 3. Componentes

### Containers

| Container | Tecnologia | Papel |
|---|---|---|
| nginx | nginx 1.27 | Serve estáticos, aplica gzip e repassa o PHP por FastCGI |
| app | PHP 8.2 FPM, Laravel 10 | Painel e API |
| worker | `queue:work` | Processa as filas `notificacoes` e `default` ([ADR-004](adrs/ADR-004-lembretes-em-fila-redis-com-worker-dedicado.md)) |
| scheduler | `schedule:work` | Roda `lembretes:enfileirar` a cada 10 minutos |
| postgres | PostgreSQL 16 | Dados da aplicação, tokens e jobs que falharam |
| redis | Redis 7 | Filas ([ADR-004](adrs/ADR-004-lembretes-em-fila-redis-com-worker-dedicado.md)), sessão ([ADR-011](adrs/ADR-011-sessao-no-redis.md)), cache e travas |
| s3 | Amazon S3; S3Mock em desenvolvimento | Anexos ([ADR-010](adrs/ADR-010-anexos-no-s3-com-url-pre-assinada.md)) |

### Módulos da aplicação

| Módulo | Onde | Papel |
|---|---|---|
| Tenancy | `app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php` | Define a clínica atual e filtra as consultas |
| Agenda | `app/Agenda/Disponibilidade.php` | Horários livres, conflitos, bloqueios e feriados |
| Lembretes | `app/Lembretes/`, `app/Jobs/EnviarLembreteAgendamento.php` | Canais atrás de uma interface ([ADR-005](adrs/ADR-005-interface-de-canal-para-lembretes.md)) |
| Anexos | `app/Anexos/ArmazenamentoAnexos.php` | Grava no S3 e gera a URL temporária |
| Criptografia | `app/Criptografia/HashCpf.php` | Hash do CPF para a busca ([ADR-012](adrs/ADR-012-criptografia-por-campo-com-hash-de-cpf.md)) |
| Eventos | `app/Events/`, `app/Listeners/` | Reações à mudança de status ([ADR-014](adrs/ADR-014-evento-de-dominio-para-status-do-agendamento.md)) |

### Sistemas externos

- **WhatsApp Cloud API:** canal principal dos lembretes ([ADR-015](adrs/ADR-015-whatsapp-como-canal-principal-com-fallback-para-sms.md)).
- **Twilio:** SMS, usado como fallback ([ADR-006](adrs/ADR-006-sms-pelo-twilio-nos-lembretes.md)).
- **Sentry:** recebe as exceções.
- **App do paciente:** cliente da API, fora deste repositório.

## 4. Fluxo de requisição

### Marcação pelo app

```mermaid
sequenceDiagram
    participant P as App do paciente
    participant N as nginx
    participant A as Aplicação
    participant B as PostgreSQL
    P->>N: POST /api/v1/agendamentos com Bearer token
    N->>A: FastCGI
    A->>B: Sanctum busca o token e o paciente
    A->>A: IdentificarTenant define a clínica do paciente
    A->>B: Abre transação e trava o profissional
    A->>B: Confere conflito e horários livres
    alt horário ocupado
        A-->>P: 409
    else fora da agenda
        A-->>P: 422
    else livre
        A->>B: Cria o agendamento
        A-->>P: 201
    end
```

No painel, o caminho é o mesmo até a aplicação, mas a autenticação usa a sessão guardada no Redis e a resposta é HTML ou um redirecionamento.

### Lembretes

1. A cada 10 minutos, o scheduler roda `lembretes:enfileirar`, que percorre as clínicas e calcula a hora atual no fuso de cada uma.
2. Agendamentos ativos das próximas 24 horas, ainda sem lembrete, viram um job cada. Uma trava de uma hora no cache evita repetição.
3. O worker carrega o agendamento e tenta o WhatsApp, se o paciente aceitou; se não puder ou falhar, tenta o SMS.
4. No sucesso, grava `lembrete_enviado_em`. Se todos os canais falharem, o job tenta de novo, até 3 vezes.

### Anexos

O upload passa pela aplicação e vai para o S3. No download, a aplicação confere o acesso e redireciona o navegador para uma URL que vale 10 minutos.

## 5. Modelo de dados

```mermaid
erDiagram
    tenants ||--o{ users : tem
    tenants ||--o{ profissionais : tem
    tenants ||--o{ servicos : tem
    tenants ||--o{ pacientes : tem
    profissionais ||--o{ disponibilidades : atende
    profissionais |o--o{ bloqueios : bloqueia
    pacientes ||--o{ agendamentos : marca
    profissionais ||--o{ agendamentos : realiza
    servicos ||--o{ agendamentos : define
    agendamentos ||--o{ anexos : tem
    pacientes ||--o{ lista_espera : aguarda
    profissionais |o--o{ lista_espera : preferido
    servicos |o--o{ lista_espera : desejado
    pacientes ||--o{ personal_access_tokens : usa
```

- Todas as tabelas da clínica têm `tenant_id`, inclusive as que o diagrama não liga a `tenants`.
- `pacientes.cpf` e `agendamentos.notas_clinicas` são gravados criptografados; `pacientes.cpf_hash` atende a busca.
- Um bloqueio sem profissional vale para a clínica inteira.
- Status do agendamento: agendado, confirmado, cancelado, faltou e realizado.
- `tenants.timezone` guarda o fuso da clínica. Os horários são gravados sem fuso.
- `failed_jobs` guarda os jobs que esgotaram as tentativas.

## 6. Interfaces públicas

### API do app

REST em JSON, com a versão na URL ([ADR-007](adrs/ADR-007-api-rest-com-versao-na-url.md)). Exceto o login, tudo exige Bearer token ([ADR-008](adrs/ADR-008-sanctum-com-token-opaco-na-api.md)).

| Método e rota | Função |
|---|---|
| `POST /api/v1/auth/token` | Login com e-mail, senha e slug da clínica |
| `GET /api/v1/horarios` | Horários livres por profissional, serviço e data |
| `GET /api/v1/agendamentos` | Agendamentos do paciente, 20 por página |
| `POST /api/v1/agendamentos` | Marca; com `reagendar_de`, também cancela o anterior |
| `DELETE /api/v1/agendamentos/{id}` | Cancela |

### Painel e operação

- Painel web em `/agenda`, `/agendamentos`, `/anexos`, `/pacientes`, `/profissionais` e `/lista-espera`.
- `GET /health`, sem autenticação.
- Comandos: `lembretes:enfileirar`, `relatorios:faltas` e `pacientes:criptografar`.

## 7. Escalabilidade

- A aplicação não guarda estado em disco: sessão no Redis e anexos no S3. Isso permite mais de uma instância.
- O envio de lembretes é assíncrono e separado das requisições.
- Uma migration roda uma vez, qualquer que seja o número de clínicas.
- A API limita cada usuário a 60 requisições por minuto; sem usuário, o limite é por IP.
- Postgres e Redis são compartilhados por todas as clínicas. O repositório não mostra réplicas nem particionamento.

## 8. Segurança

- **Autenticação:** sessão para a equipe; token opaco para o paciente.
- **Isolamento entre clínicas:** escopo global por `tenant_id`, coberto por `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`.
- **Dados sensíveis:** CPF e notas clínicas criptografados por campo, com chave separada para o hash.
- **Anexos:** entregues só por URL temporária. O bloqueio de acesso público do bucket foi registrado em 2021 no Slack e não pode ser conferido aqui.
- **Entrada:** validação nos controllers, proteção CSRF no painel e senhas com hash.

## 9. Observabilidade

- **Erros:** o Sentry recebe as exceções não tratadas, se `SENTRY_LARAVEL_DSN` estiver definido. No `.env.example`, o trace está em 0.
- **Logs:** vão para a saída de erro do container na configuração de exemplo. Incluem mudanças de status e falhas de canal.
- **Saúde:** `/health` responde fixo `ok`, sem testar banco, Redis ou S3.
- **Jobs:** as falhas ficam em `failed_jobs`.
- Não há métricas nem painéis de monitoramento no repositório.

## 10. Riscos

| Risco | Evidência |
|---|---|
| O escopo por clínica não filtra nada quando nenhuma clínica está definida, como nos comandos e no worker. Hoje esses pontos filtram por conta própria ou buscam por id | `app/Tenancy/TenantScope.php` |
| `tenant_id` aceita nulo nas tabelas que vieram dos schemas | `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` |
| Os papéis de usuário são só exibidos. Nenhuma rota restringe por papel, então a recepção acessa o mesmo que o administrador | `app/Models/User.php`, `routes/web.php` |
| O painel confere conflito de horário sem transação nem trava, ao contrário da API. Duas marcações simultâneas podem se sobrepor | `app/Http/Controllers/AgendamentoController.php` |
| O token do paciente não expira, e não há rota de logout ou revogação | `config/sanctum.php`, `routes/api.php` |
| O "aviso" da lista de espera só grava data e log; ninguém recebe mensagem | `app/Listeners/AvisarListaEspera.php` |
| Se o envio der certo e o job cair antes de gravar `lembrete_enviado_em`, o lembrete pode se repetir | `app/Jobs/EnviarLembreteAgendamento.php` |
| Fila, sessão e cache dependem do mesmo Redis | `config/queue.php`, `config/session.php`, `config/cache.php` |
| A aplicação confia em qualquer proxy | `app/Http/Middleware/TrustProxies.php` |
| O container da aplicação roda migrations e seed ao subir. O seed só age num banco sem clínicas, mas cria usuários com senha conhecida. As fontes não dizem se a produção usa esse entrypoint | `docker/entrypoint.sh`, `database/seeders/DatabaseSeeder.php` |
| Não há no código tela ou comando para criar clínica, usuário, profissional ou entrada na lista de espera; só o seed cria. As fontes não explicam como isso é feito em produção | `routes/web.php`, `app/Console/Commands/` |
| O `docs/ARQUITETURA.md` ainda descreve schemas por clínica, SMTP e disco local, o que pode enganar pessoas e agentes | `docs/ARQUITETURA.md` |
