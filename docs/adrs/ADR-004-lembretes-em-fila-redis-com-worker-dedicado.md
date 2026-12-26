# ADR-004: Lembretes em fila Redis com worker dedicado

- **Status:** Accepted
- **Data:** 2020-02-12
- **Decisores:** Rafael Lima, Marcos Teixeira, Juliana Prado
- **Relações:**
  - relates to [ADR-005](ADR-005-interface-de-canal-para-lembretes.md)
  - relates to [ADR-009](ADR-009-migracao-da-vps-para-a-aws.md)

## Contexto

O comando `lembretes:enviar` mandava os e-mails de forma síncrona e o cron o chamava a cada 10 minutos. Em 2020-02-10 uma execução levou 14 minutos: a seguinte começou antes de a anterior acabar e as duas pegaram os mesmos agendamentos. Pacientes receberam o lembrete duas ou três vezes.

## Opções consideradas

- **Só `withoutOverlapping` no agendamento:** resolve a duplicação, não o tempo; os lembretes atrasariam.
- **Fila no driver `database`:** a mais fácil, mas o polling e o lock pesariam no Postgres, já apertado na VPS, e havia dúvida sobre em qual schema a tabela ficaria.
- **Amazon SQS:** a empresa não estava na AWS, e Rafael não quis abrir conta só para ter fila.
- **Redis com worker separado:** escolhida, por ser leve.

## Decisão

Enfileirar os lembretes no Redis e processá-los num worker dedicado. O comando passa a ser `lembretes:enfileirar`, que só seleciona e despacha um job `EnviarLembreteAgendamento` por lembrete, na fila `notificacoes`. Uma trava no cache impede despachar o mesmo lembrete duas vezes, e o `withoutOverlapping` entra junto.

## Consequências

### Positivas

- O comando passou a rodar em 3 segundos, e não houve nova queixa de duplicação no dia seguinte (canal #arquitetura, 2020-02-17 e 18).
- No incidente de 2022-04-12, os jobs ficaram no Redis e puderam ser reprocessados.

### Negativas

- Dois processos a mais para operar, Redis e worker, e a necessidade de registrar falhas (`6252025`).
- Timeout e tentativas passaram a precisar de calibração: em março de 2024, valores incompatíveis entre job e worker prenderam e repetiram lembretes, até o ajuste em `83763e2`.

## Needs Input

- Se o SQS foi reavaliado depois da ida para a AWS. Rafael disse que reveria; nenhuma fonte mostra que isso ocorreu.

## Evidências

- Commits: `e4cf1d5` (2020-02-12), `2fb26b9`, `d79772d`, `6252025`, `8142e75`.
- Arquivos: `app/Jobs/EnviarLembreteAgendamento.php`, `app/Console/Commands/EnfileirarLembretes.php`, `app/Console/Kernel.php`, `docker-compose.yml`.
- Rastros: `contexto/slack/arquitetura.md`, 2020-02-11 a 2020-02-18 e 2024-03-12; `docs/postmortems/2022-04-12-deploy-travado.md`.
