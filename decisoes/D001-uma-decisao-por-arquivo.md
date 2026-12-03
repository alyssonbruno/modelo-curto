# D001: Registrar cada decisão num arquivo, na pasta `decisoes/`

- **Situação:** Aceita
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a pessoa responsável, com o pedido "aceito todas, menos a 1, separe no
  diretório decisoes, com o indice das decisões no readme.md, um arquivo por decisão",
  registrado no registro da sessão

**Contexto.** A IA não se lembra das conversas anteriores, e as decisões precisam ficar escritas
na pasta. O modelo completo guarda cada decisão num arquivo próprio (uma ADR), com um programa que
numera e monta o índice. O modelo curto não tem programas.

**Opções consideradas.** Um arquivo só com todas as decisões: foi a primeira proposta desta
decisão, recusada pela pessoa responsável. Um arquivo por decisão, numa pasta própria, com o
índice num `README.md` mantido à mão: cada decisão fica fácil de citar e de abrir. Não registrar:
as decisões se perdem entre as conversas.

**Decisão.** Cada decisão fica num arquivo próprio da pasta `decisoes/`, com o nome
`D00N-titulo-curto.md`. O índice fica em `decisoes/README.md`, com as regras de registro. O
formulário de uma decisão nova fica em `modelos/decisao.md`. Continuam as regras do modelo
completo: três situações, decisão aceita que não se edita e substituição por inteiro.

**Consequências.** O índice é mantido à mão: cada decisão nova e cada mudança de situação mudam
também a tabela do `README.md`. Ao abrir a sessão, a IA confere se cada arquivo da pasta está no
índice com a situação certa e avisa a pessoa responsável se algo não bate.
