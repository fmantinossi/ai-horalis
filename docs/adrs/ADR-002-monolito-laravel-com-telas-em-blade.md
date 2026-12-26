# ADR-002: Monólito Laravel com telas em Blade

- **Status:** Accepted
- **Data:** 2019-04-02
- **Decisores:** Helena Duarte, Rafael Lima, Juliana Prado
- **Relações:**
  - relates to [ADR-007](ADR-007-api-rest-com-versao-na-url.md)

## Contexto

O MVP precisava estar em produção em três meses, prazo que a CEO chamou de inegociável, para três clínicas parceiras. O time técnico eram duas pessoas. As telas previstas eram formulários e listagens.

## Opções consideradas

- **Monólito em PHP com Laravel e telas em Blade:** o time já dominava a stack e tinha entregado projetos assim.
- **Back-end em Node com SPA em React:** descartada. Ninguém tinha experiência real com a combinação, e o prazo não comportava a curva de aprendizado nem dois projetos em paralelo.

## Decisão

Construir um monólito em Laravel, com as telas renderizadas no servidor em Blade e sem front-end separado. A ata formaliza em 2019-04-02 o que o repositório já indicava na véspera: `c5c258b` cria o projeto e `92b00f0` remove o front-end do esqueleto.

## Consequências

### Positivas

- O MVP entrou no ar para as três parceiras em 2019-07-01, dentro do prazo (canal #arquitetura).
- Não há build de JavaScript: o visual vem de `public/css/painel.css`.
- A API do app pôde nascer dentro da mesma aplicação em 2021.

### Negativas

- Não havia interface para clientes que não fossem o navegador. O app do paciente exigiu criar uma API (canal #arquitetura, 2021-02-17).
- Painel, API, comandos e jobs compartilham código e publicação. No incidente de 2022-04-12, a mesma release derrubou o painel e o app.

## Needs Input

- Nada essencial. A ata registra motivos e alternativa.

## Evidências

- Commits: `c5c258b`, `92b00f0` (2019-04-01).
- Arquivos: `composer.json`, `routes/web.php`, `resources/views/layouts/painel.blade.php`.
- Rastros: `contexto/atas/2019-04-02-kickoff-tecnico.md`, seções 1 e 2; `docs/ARQUITETURA.md`; `contexto/slack/arquitetura.md`, 2019-07-01 e 2021-02-17; `docs/postmortems/2022-04-12-deploy-travado.md`.
