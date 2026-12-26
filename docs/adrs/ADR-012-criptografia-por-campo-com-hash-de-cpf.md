# ADR-012: Criptografia por campo, com hash para a busca por CPF

- **Status:** Accepted
- **Data:** 2022-05-04
- **Decisores:** Rafael Lima, por recomendação de Paula Mendes (DPO)
- **Relações:** nenhuma declarada a partir desta ADR; a [ADR-013](ADR-013-schema-unico-com-tenant-id.md) depende dela

## Contexto

O time avaliava juntar os dados das clínicas numa base só, o que eliminaria a separação física. Consultada, a DPO respondeu que a LGPD não proíbe isso, mas que a proteção existente se perderia. A recepção busca pacientes por CPF o tempo todo, e um CPF criptografado não pode ser pesquisado diretamente.

## Opções consideradas

- **Criptografia por campo na aplicação, com hash de chave própria para a busca:** adotada.
- **Contar só com a criptografia em repouso do RDS:** não basta, segundo a DPO. Ela protege o disco e o backup, não uma consulta que traga registros de outra clínica.
- **Unificar e criptografar depois, ou as duas coisas juntas:** não recomendado pela DPO.

## Decisão

Gravar `cpf` e `notas_clinicas` criptografados pela aplicação, com o cast `encrypted` do Laravel. Ao lado do CPF, guardar `cpf_hash`, um HMAC-SHA256 com chave separada, para a busca. Tudo isso entra em produção antes de qualquer unificação.

A data é a da resposta de Rafael à DPO, em que ele assume o compromisso.

## Consequências

### Positivas

- Quem lê a tabela diretamente vê só texto cifrado nesses campos.
- A busca por CPF continua funcionando, pelo hash.
- A condição para unificar as bases foi atendida.

### Negativas

- A busca por CPF exige o número completo: compara hashes iguais, não trechos.
- Os dados existentes precisaram ser convertidos por um comando próprio (`1896d92`).
- Há mais uma chave a guardar fora do banco, `CPF_HASH_KEY`, além da chave da aplicação.

## Needs Input

- Se existe plano de rotação das duas chaves.

## Evidências

- Commits: `1be1d22` (2022-05-10), `98ff77d` (2022-05-12), `1896d92` (2022-05-17), `0b019de`.
- Arquivos: `app/Models/Paciente.php`, `app/Models/Agendamento.php`, `app/Criptografia/HashCpf.php`, `app/Console/Commands/CriptografarDadosPacientes.php`, `app/Http/Controllers/PacienteController.php`.
- Rastros: `contexto/emails/2022-05-03-dpo-criptografia.md`, mensagens de 2022-05-03 e 2022-05-04; `contexto/atas/2022-05-20-reuniao-tenancy.md`.
