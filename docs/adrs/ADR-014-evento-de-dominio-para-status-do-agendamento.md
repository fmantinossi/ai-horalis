# ADR-014: Evento de domínio para a mudança de status do agendamento

- **Status:** Accepted
- **Data:** 2022-10-04
- **Decisores:** Needs Input (o commit é de Marcos Teixeira)
- **Relações:** nenhuma

## Contexto

Até outubro de 2022, o painel e a API alteravam o status do agendamento gravando o campo direto no controller. O commit `8aad4ed` concentra a mudança em `Agendamento::alterarStatus()`, que grava e dispara um evento. Nenhum rastro comenta essa escolha, então o problema que ela queria resolver não está documentado.

## Opções consideradas

- **Evento disparado pelo model, com listeners registrados:** adotada.
- **Outras:** Needs Input. Nenhuma fonte registra alternativas.

## Decisão

Toda mudança de status passa por `alterarStatus()` e dispara `AgendamentoStatusAlterado`, com o agendamento e o status anterior. As reações ficam em listeners registrados no `EventServiceProvider`.

## Consequências

### Positivas

- Painel e API passaram a usar o mesmo caminho para mudar o status (`8aad4ed`).
- Novas reações entram sem tocar nos controllers: primeiro o registro em log (`9c5c3ab`), um ano depois a lista de espera (`3f24942`).

### Negativas

- Os listeners não usam a fila: rodam dentro da requisição que mudou o status.
- O efeito de uma mudança de status não aparece no controller; é preciso consultar o registro de listeners.

## Needs Input

- Por que adotar eventos.
- Quais alternativas foram consideradas.
- Se os listeners são síncronos de propósito.

## Evidências

- Commits: `8aad4ed` (2022-10-04), `9c5c3ab` (2022-10-06), `3f24942` (2023-11-14).
- Arquivos: `app/Events/AgendamentoStatusAlterado.php`, `app/Models/Agendamento.php`, `app/Providers/EventServiceProvider.php`, `app/Listeners/RegistrarMudancaDeStatus.php`, `app/Listeners/AvisarListaEspera.php`.
- Rastros: nenhum encontrado.
