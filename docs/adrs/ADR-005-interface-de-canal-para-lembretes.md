# ADR-005: Interface de canal para os lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima
- **Relações:**
  - amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-para-sms.md)
  - relates to [ADR-004](ADR-004-lembretes-em-fila-redis-com-worker-dedicado.md)

## Contexto

O time ia acrescentar o SMS aos lembretes, e Helena pediu que o sistema ficasse preparado para o WhatsApp. O envio acontecia dentro do job criado na ADR-004.

## Opções consideradas

- **Interface `CanalLembrete`, com uma implementação por canal:** escolhida.
- **Chamar o Twilio direto no job:** descartada por Rafael, porque outro canal viria depois.
- **Cada clínica escolher o canal:** levantada por Juliana. Ficou para depois: "por enquanto simples: um canal pra todo mundo".

## Decisão

O job envia por uma interface `CanalLembrete`. O e-mail vira uma implementação dela, e cada canal novo é mais uma. O canal ativo é único para todas as clínicas e vem do `.env`.

A regra de canal único deixou de valer com a ADR-015, que usa uma lista ordenada de canais e acrescenta o método `aceita()` à interface.

## Consequências

### Positivas

- O WhatsApp entrou em 2023 como mais uma implementação, quase sem mexer no job (canal #geral, 2023-09-12).
- Um canal `log` pôde ser usado em desenvolvimento (`8e6ba6a`).

### Negativas

- As clínicas não escolhem o próprio canal: a configuração vale para todas.
- O contrato precisou mudar para suportar mais de um canal ativo (`16d93d2`).

## Needs Input

- Nada essencial. A conversa de 2020-03-10 registra motivo e alternativas.

## Evidências

- Commits: `850b301` (2020-03-10), `8e6ba6a`, `16d93d2`.
- Arquivos: `app/Lembretes/CanalLembrete.php`, `app/Providers/AppServiceProvider.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md`, 2020-03-10; `contexto/slack/geral.md`, 2023-09-12.
