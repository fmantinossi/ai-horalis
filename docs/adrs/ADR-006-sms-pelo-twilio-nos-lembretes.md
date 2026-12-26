# ADR-006: SMS pelo Twilio nos lembretes

- **Status:** Accepted
- **Data:** 2020-03-10
- **Decisores:** Rafael Lima, Helena Duarte
- **Relações:**
  - amended by [ADR-015](ADR-015-whatsapp-como-canal-principal-com-fallback-para-sms.md)
  - depends on [ADR-005](ADR-005-interface-de-canal-para-lembretes.md)

## Contexto

Seis clínicas disseram a Helena que os pacientes não liam e-mail. A Odonto Vila Mariana mediu 22% de faltas em fevereiro de 2020. As clínicas pediam SMS, e muitas pediam WhatsApp.

## Opções consideradas

- **SMS por provedor externo, o Twilio:** escolhida. Rafael citou a API simples e o número brasileiro.
- **Continuar só no e-mail, com outro texto e horário:** sugerida por Marcos e recusada, porque o paciente não abre o e-mail.
- **WhatsApp:** adiado; o canal oficial era "bem burocrático" na época.

## Decisão

Enviar os lembretes por SMS, usando o Twilio, como implementação da interface `CanalLembrete`. O SMS substitui o e-mail como canal ativo.

Desde a ADR-015 o SMS não é mais o canal principal: é o fallback do WhatsApp.

## Consequências

### Positivas

- O SMS entrou em produção em 2020-03-16, seis dias depois da conversa.
- Continua atendendo quem não aceitou WhatsApp ou quando a mensagem falha.

### Negativas

- Custo por mensagem, que Rafael chamou de caro em 2023.
- As faltas ficaram em 18% nas clínicas do piloto do WhatsApp enquanto o canal era o SMS.
- Dependência de um provedor externo: a instabilidade do Twilio em março de 2024 prendeu e repetiu lembretes.

## Needs Input

- Se outros provedores de SMS foram comparados. A fonte cita só o Twilio.

## Evidências

- Commits: `8aad430` (2020-03-12), `ecca671` (2020-03-16).
- Arquivos: `app/Lembretes/Canais/SmsTwilio.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/arquitetura.md`, 2020-03-10, 2020-03-16 e 2024-03-12; `contexto/slack/geral.md`, 2023-09-12.
