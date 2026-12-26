# ADR-015: WhatsApp como canal principal, com fallback para SMS

- **Status:** Accepted
- **Data:** 2023-09-12
- **Decisores:** Rafael Lima (anúncio), com participação de Juliana Prado e Marcos Teixeira
- **Relações:**
  - amends [ADR-005](ADR-005-interface-de-canal-para-lembretes.md)
  - amends [ADR-006](ADR-006-sms-pelo-twilio-nos-lembretes.md)
  - depends on [ADR-005](ADR-005-interface-de-canal-para-lembretes.md)

## Contexto

As clínicas pediam WhatsApp desde 2020. Num piloto com 40 clínicas, em julho e agosto de 2023, as faltas caíram de 18% para 11%. O SMS era caro por mensagem e, segundo Rafael, muito menos lido.

## Opções consideradas

- **WhatsApp direto pela Cloud API da Meta, com SMS de fallback:** escolhida. Exige um template aprovado e uma chamada HTTP por lembrete.
- **Continuar só com o SMS:** é a situação dos 18% de faltas no piloto.
- **WhatsApp por um intermediário (BSP):** dois foram avaliados. Cobram por cima do preço da Meta e seriam mais um intermediário com dados de paciente.

## Decisão

Usar o WhatsApp como canal principal dos lembretes em todas as clínicas, pela Cloud API. Ele só vai para quem tem `aceita_whatsapp` marcado; sem aceite, ou se o envio falhar, sai o SMS.

Isso altera a ADR-005, que previa um canal único: a interface ganha `aceita()` e os canais viram uma lista ordenada. Altera também a ADR-006: o SMS passa de principal a fallback.

### Divergência entre as fontes

O anúncio cita um piloto em julho e agosto de 2023, mas o código do canal só entra na `main` em 2023-09-05 (`174d1ba`). As fontes não explicam como o piloto rodou antes disso. Esta ADR usa a data do anúncio e do commit `16d93d2`, que coincidem.

## Consequências

### Positivas

- Faltas de 18% para 11% nas clínicas do piloto.
- Uma falha no WhatsApp não impede o lembrete: o SMS é tentado em seguida.

### Negativas

- É preciso registrar o aceite do paciente (`e1dc55f`).
- São dois provedores externos para manter, com credenciais próprias.
- O texto depende de um template aprovado pela Meta.

## Needs Input

- Quando a escolha foi feita, já que o anúncio é posterior ao piloto.
- Com que código o piloto rodou.

## Evidências

- Commits: `174d1ba` (2023-09-05), `e1dc55f` (2023-09-06), `16d93d2` (2023-09-12), `0e38e8f`.
- Arquivos: `app/Lembretes/Canais/WhatsAppCloud.php`, `app/Lembretes/CanalComFallback.php`, `app/Lembretes/FabricaDeCanais.php`, `config/lembretes.php`.
- Rastros: `contexto/slack/geral.md`, 2023-09-12; `contexto/slack/arquitetura.md`, 2020-03-10.
