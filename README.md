# Arqueologia de decisões da Horalis

Reconstrução das decisões arquiteturais da Horalis, de 2019 a 2025, e retrato do sistema de hoje, a partir do código, do histórico do git e de rastros incompletos. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

## Como navegar

Ordem sugerida de leitura:

1. [Índice das ADRs](docs/adrs/README.md): linha do tempo, grafo de relações e candidatos descartados.
2. [ADR-003](docs/adrs/ADR-003-um-schema-por-clinica.md), [ADR-012](docs/adrs/ADR-012-criptografia-por-campo-com-hash-de-cpf.md) e [ADR-013](docs/adrs/ADR-013-schema-unico-com-tenant-id.md): a maior mudança do sistema, do schema por clínica ao schema único.
3. As demais ADRs, em `docs/adrs/`.
4. [HLD](docs/HLD.md): o sistema como está hoje, com riscos.
5. Diagramas C4: [contexto](docs/c4/horalis-c1.puml), [containers](docs/c4/horalis-c2.puml) e [componentes](docs/c4/horalis-c3.puml).
6. [Segunda análise](docs/adrs/analise.md) e [mapeamento](docs/adrs/mapeamento.md): os bastidores do levantamento.

## Ferramentas

| Ferramenta | Papel |
|---|---|
| Claude Code, com o modelo Claude Opus 5.6 | Leu as fontes, propôs o plano, fez a segunda análise e redigiu as ADRs, o HLD, os diagramas e este README |
| Script de validação em Python, escrito pelo Claude Code | Conferiu hashes, caminhos, datas, seções, links, pares de relações e o grafo contra os metadados. Ficou fora do repositório |
| PlantUML e Mermaid CLI, via Docker | Compilaram e renderizaram os diagramas. Não são IA |

Os plugins do professor não foram usados do plano em diante. Do mapeamento inicial não há registro.

## Como o trabalho foi organizado

1. **Mapeamento.** Um primeiro levantamento com IA listou 15 candidatas, evidências e lacunas. O prompt dessa etapa não foi guardado.
2. **Plano.** Pedi uma proposta de solução antes de qualquer escrita e a comentei. Dos comentários saíram duas regras: compilar os diagramas sempre via Docker e refazer a análise, já que o prompt do mapeamento se perdeu.
3. **Segunda análise.** O histórico, o código e os rastros foram relidos para tentar refutar o mapeamento. A lista de ADRs se manteve; três relações e os descartes mudaram.
4. **ADRs**, uma por decisão, e depois o índice.
5. **C4 e HLD**, só a partir do HEAD. O C1 foi compilado antes de os outros níveis serem escritos.
6. **Verificação**, com o script e os comandos do enunciado.

A regra em todas as etapas foi a mesma: o commit prova o que mudou e quando; só um rastro prova o porquê. Sem rastro, a ADR traz Needs Input.

## Prompts

Os pedidos que escrevi foram curtos. Estes dois definiram o rumo:

```text
Elabore uma proposta de solução para o desafio descrito no @README.md
```

```text
Não lembro do prompt utilizado para gerar o mapeamento, caso seja necessário,
gere uma nova análise.
```

A partir do plano aprovado, o Claude Code escreveu os prompts de trabalho e os seguiu. Os quatro estão na [segunda análise](docs/adrs/analise.md). Os dois mais importantes:

```text
Para cada linha do mapeamento.md, abra o diff dos commits citados e tente refutar
a afirmação. Procure: relação declarada que o diff não sustenta, relação que o
diff mostra e a tabela não tem, dependência do composer.json ou serviço do
docker-compose.yml sem menção, e fala do Slack que o código não cumpriu.
Registre cada diferença com o hash ou o rastro que a prova.
```

```text
Escreva a ADR em MADR a partir das evidências desta linha, uma decisão por arquivo.
Status e termos de relação em inglês, data AAAA-MM-DD igual à de um commit ou
rastro citado. Alternativa só entra se alguém a mencionou numa fonte.
Consequência só entra se um commit, arquivo ou rastro a mostra.
Se as fontes divergem, registre as duas versões, diga qual adotou e por quê.
Não avalie se a decisão foi boa: risco de hoje vai para o HLD.
```

## Erros da IA

Todos estavam no primeiro mapeamento e apareceram na segunda análise, quando cada linha foi confrontada com os diffs.

1. **O WhatsApp não mudou só o papel do SMS.** O mapeamento dizia que a decisão de 2023 apenas dependia da interface de canais.
   - Evidência: `16d93d2` acrescenta `aceita()` à interface e troca o canal único por uma lista em `config/lembretes.php`.
   - Correção: a ADR-015 também emenda a ADR-005, com o par registrado nas duas.

2. **"Um token por dispositivo" era fala, não fato.** O mapeamento repetiu a frase do Slack como descrição da decisão.
   - Evidência: em `app/Http/Controllers/Api/V1/AuthController.php`, o dispositivo só dá nome ao token, e um novo login não apaga o anterior.
   - Correção: a ADR-008 registra a diferença e deixa a intenção como Needs Input.

3. **Faltava a relação entre o schema único e a API.** O mapeamento não ligava as duas decisões.
   - Evidência: a ata de 2022-05-20 manda adaptar a API para levar a clínica no token, e `9356b12` remove o header `X-Clinica` combinado em 2021.
   - Correção: a ADR-013 emenda a ADR-008.

4. **O advogado não escolheu os schemas.** O mapeamento atribuía o motivo à "orientação do advogado", como o documento de 2019.
   - Evidência: a ata do kickoff diz que ele pediu o isolamento mais forte que fosse viável; a escolha foi da reunião.
   - Correção: a ADR-003 registra a divergência e adota a ata.

## Limites

- A segunda análise não foi às cegas: quem a fez já conhecia o mapeamento.
- O que só existe em produção vem de rastros de 2021 e 2022 e pode ter mudado.
- Os itens marcados como Needs Input dependem de pessoas que participaram das decisões.

## Como verificar

```bash
docker run --rm -v "$PWD/docs/c4:/d:ro" plantuml/plantuml -checkonly "/d/*.puml"
git merge-base --is-ancestor 683762f main
git diff --stat 683762f main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
```

Para rodar a aplicação, as instruções estão no README anterior: `git show dafd64b:README.md`.
