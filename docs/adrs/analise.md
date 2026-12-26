# Segunda análise das fontes

Artefato intermediário, não é uma ADR. Refaz o levantamento do [mapeamento.md](mapeamento.md), cujo prompt não foi guardado, e registra onde os dois diferem. O mapeamento ficou como estava; onde houver conflito, vale este arquivo.

**Limite do método:** quem fez esta análise já tinha lido o mapeamento. Ela é uma conferência contra as fontes, não um levantamento às cegas.

## Prompts seguidos

Escritos pelo Claude Code a pedido do usuário, a partir do plano que ele aprovou, e executados na mesma sessão.

### P1. Levantamento de decisões

```text
Leia o git log inteiro da main, o código no HEAD e todos os rastros (contexto/,
docs/ARQUITETURA.md, docs/postmortems/). Liste as decisões que mudaram estrutura,
dependência externa, persistência, comunicação ou segurança.
Para cada uma traga: data, hash, arquivo e o trecho do rastro que dá o motivo.
O commit prova o que mudou e quando; só um rastro prova o porquê.
Se nenhum rastro der o motivo ou as alternativas, escreva "Needs Input" e diga o
que falta saber. Não complete com o que seria razoável.
```

### P2. Confronto com o mapeamento

```text
Para cada linha do mapeamento.md, abra o diff dos commits citados e tente refutar
a afirmação. Procure: relação declarada que o diff não sustenta, relação que o
diff mostra e a tabela não tem, dependência do composer.json ou serviço do
docker-compose.yml sem menção, e fala do Slack que o código não cumpriu.
Registre cada diferença com o hash ou o rastro que a prova.
```

### P3. Redação de cada ADR

```text
Escreva a ADR em MADR a partir das evidências desta linha, uma decisão por arquivo.
Status e termos de relação em inglês, data AAAA-MM-DD igual à de um commit ou
rastro citado. Alternativa só entra se alguém a mencionou numa fonte.
Consequência só entra se um commit, arquivo ou rastro a mostra.
Se as fontes divergem, registre as duas versões, diga qual adotou e por quê.
Não avalie se a decisão foi boa: risco de hoje vai para o HLD.
```

### P4. Retrato do HEAD

```text
Descreva só o que existe no HEAD. Para cada componente ou relação, aponte o arquivo
que a prova. docs/ARQUITETURA.md é de 2019: não use como fonte do estado atual.
O que só vale em produção e não está no repositório precisa do rastro e da data dele.
```

## Diferenças em relação ao mapeamento

| Tema | O mapeamento diz | As fontes mostram | Efeito |
|---|---|---|---|
| 015 e 005 | A 015 só depende da 005 | `16d93d2` acrescenta o método `aceita()` à interface `CanalLembrete` e troca o canal único (`LEMBRETES_CANAL`) por uma lista em `config/lembretes.php`. O canal único era parte do combinado em 2020-03-10 | A 015 também emenda a 005 |
| 013 e 008 | Sem relação | A ata de 2022-05-20 atribui a adaptação da API para levar a clínica no token, e `9356b12` elimina o header `X-Clinica` combinado em 2021-02-18 | A 013 emenda a 008 |
| 011 | Depende da 009 | A conexão Redis da aplicação vem da fila (`e4cf1d5`, `2fb26b9`); Rafael diz que a sessão "usa a conexão que já existe" | A 011 depende da 004 e se relaciona com a 009 |
| 008, "um token por dispositivo" | Repete a frase do Slack | `app/Http/Controllers/Api/V1/AuthController.php` só usa o dispositivo como nome do token. Um novo login não apaga o anterior | A ADR registra a diferença |
| 013, efeito no app | Não menciona | O comando de `f60eb60` avisa que os tokens não são copiados e que os pacientes precisam entrar de novo | Entra nas consequências negativas |
| 003, papel do advogado | "Orientação do advogado" | A ata diz que ele pediu o isolamento mais forte que fosse viável; a escolha por schema foi da reunião. O `docs/ARQUITETURA.md` atribui a ele a orientação | A ADR registra a divergência |
| Sentry | Não menciona | Adotado em `2bc64ae` e presente no HEAD | Entra nos descartes e no HLD |
| Versões do Postgres e do Redis | Não menciona | `ea99585`, `3962b4f`, `c83bd4a` | Entra nos descartes |

## Resultado

As 15 candidatas se confirmam, com os mesmos números e datas. Mudam três relações, e os descartes passam de 9 para 11.
