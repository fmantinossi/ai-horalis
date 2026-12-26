# ADR-007: API REST com versão na URL

- **Status:** Accepted
- **Data:** 2021-02-17
- **Decisores:** Beatriz Nogueira, Rafael Lima
- **Relações:**
  - relates to [ADR-002](ADR-002-monolito-laravel-com-telas-em-blade.md)

## Contexto

O app do paciente ia ver horários livres, marcar, listar e cancelar consultas, e até ali tudo era Blade. Um app de loja não força atualização: pacientes ficariam meses com versões antigas, então o contrato não poderia quebrar.

## Opções consideradas

- **REST com a versão na URL (`/api/v1`):** escolhida. É mais fácil de ver no log e de rotear, e no app muda só a URL base.
- **Versão no header:** Marcos perguntou se não seria mais "correto". Beatriz concordou em parte, mas a URL venceu pela simplicidade.
- **GraphQL:** era o plano do `docs/ARQUITETURA.md` em 2019. Não aparece na conversa de 2021.

## Decisão

Expor uma API REST em `/api/v1`, dentro do mesmo monólito, em `routes/api.php`. Uma mudança grande de contrato viraria `/api/v2`, com a v1 mantida até os apps atualizarem.

## Consequências

### Positivas

- O app 3.0 continuou na v1, sem precisar de v2 (canal #arquitetura, 2023-08-01).
- O upgrade para o Laravel 10 não mudou nada para os clientes da API (canal #arquitetura, 2023-07-05).

### Negativas

- O contrato publicado limita as mudanças. O reagendamento entrou como campo opcional `reagendar_de` no endpoint existente (`09c6423`).
- Se houver uma v2, as duas versões convivem até os apps antigos sumirem.

## Needs Input

- Por que o GraphQL previsto em 2019 foi abandonado.

## Evidências

- Commits: `e75f608` (2021-03-04), `c1f87bc`, `5d1b376`, `b267361`, `09c6423`.
- Arquivos: `routes/api.php`, `app/Http/Controllers/Api/V1/AgendamentoController.php`, `app/Http/Controllers/Api/V1/HorarioController.php`.
- Rastros: `contexto/slack/arquitetura.md`, 2021-02-17, 2023-07-05 e 2023-08-01; `docs/ARQUITETURA.md`, "Próximos passos".
