# ADR-008: Sanctum com token opaco na API

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Beatriz Nogueira, Rafael Lima, Juliana Prado
- **Relações:**
  - amended by [ADR-013](ADR-013-schema-unico-com-tenant-id.md)
  - depends on [ADR-007](ADR-007-api-rest-com-versao-na-url.md)

## Contexto

O paciente precisava se autenticar na API do app. O time queria poder derrubar o acesso, por exemplo quando o paciente perde o celular ou a clínica o bloqueia.

## Opções consideradas

- **Laravel Sanctum, com token opaco guardado no banco:** escolhida. Revogar é apagar a linha, e o pacote é oficial do Laravel.
- **JWT com o pacote tymon/jwt-auth:** proposta inicial de Beatriz. Descartada porque um token sem estado é difícil de revogar; blacklist ou token curto com refresh recriariam uma sessão.

## Decisão

Autenticar a API com o Sanctum, usando um token por dispositivo.

No desenho original, a tabela de tokens ficava no schema da clínica, e o app mandava o slug no login e no header `X-Clinica`. A ADR-013 mudou essa parte: a tabela passou ao schema único e, desde `9356b12`, a clínica vem do dono do token. O slug continua só no login.

### Diferença entre a conversa e o código

O Slack fala em "um token por dispositivo". O código usa o dispositivo apenas como nome do token e não apaga o anterior num novo login. As fontes não dizem se isso foi intencional.

## Consequências

### Positivas

- O token pode ser revogado apagando a linha no banco.
- Uma dependência de terceiros a menos.

### Negativas

- A autenticação exige consultar o banco, onde o token fica guardado.
- Sem expiração configurada (`config/sanctum.php`), o token vale até ser apagado.

## Needs Input

- Se a ausência de expiração foi deliberada.
- Se um novo login no mesmo dispositivo deveria invalidar o token anterior.

## Evidências

- Commits: `4381c6b` (2021-03-02), `e75f608` (2021-03-04), `9356b12` (2022-07-12).
- Arquivos: `config/sanctum.php`, `app/Http/Controllers/Api/V1/AuthController.php`, `app/Models/Paciente.php`, `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`.
- Rastros: `contexto/slack/arquitetura.md`, 2021-02-17 e 2021-02-18.
