# Decisões

Este arquivo guarda as decisões importantes do projeto: as que custam caro desfazer, ou que
alguém questionaria ao chegar. Cada uma diz o que se decidiu, por quê e o que muda. Quem chega
depois descobre aqui por que o trabalho é como é e o que vale hoje.

## Como registrar uma decisão

- **Vira decisão aqui:** trocar de ferramenta, mudar o formato dos arquivos, a organização das
  pastas, o processo de trabalho, a licença, o público do trabalho.
- **Fica só no registro da sessão:** escolhas pequenas, como o nome de um arquivo, e o que se
  desfaz sem custo.
- **Quem decide é a pessoa responsável.** A IA propõe com a situação `Proposta`, mostra a decisão
  e as consequências e pergunta se a pessoa aceita. Só depois do "sim" a situação vira `Aceita`.
- **Decisão `Aceita` não se edita.** Para mudá-la, registre uma decisão nova que a substitua por
  inteiro e repita nela o que continua valendo. Na antiga, troque só a situação para
  `Substituída pela D00N`.
- **Uma decisão por registro**, com o próximo número livre. Copie o bloco abaixo para o fim do
  arquivo.

```markdown
## D00N: título que afirma a decisão

- **Situação:** Proposta | Aceita | Substituída pela D00N
- **Data:** AAAA-MM-DD
- **Sessão:** o nome do registro da sessão em que nasceu
- **Quem decidiu:** a pessoa responsável, ou a IA como proposta à espera de aceite

**Contexto.** O problema, para quem não participou da conversa.

**Opções consideradas.** As alternativas de verdade, com prós e contras.

**Decisão.** Uma frase clara e o porquê.

**Consequências.** Todas, inclusive as ruins e o que passa a ser obrigatório.
```

## Índice

| Nº | Decisão | Situação |
|---|---|---|
| D001 | Registrar as decisões num arquivo só | Proposta |
| D002 | Trabalhar em sessões com registro e painel de estado | Proposta |
| D003 | A pasta do Drive é a memória, e o histórico de versões guarda o passado | Proposta |
| D004 | Proteger com regras escritas e com a conferência da pessoa responsável | Proposta |
| D005 | Instruções num arquivo só, que aponta para os procedimentos | Proposta |
| D006 | Textos sob a licença CC BY 4.0 | Proposta |

Atualize esta tabela a cada decisão nova e a cada mudança de situação.

## D001: Registrar as decisões num arquivo só

- **Situação:** Proposta
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a IA, como proposta à espera de aceite

**Contexto.** O modelo completo guarda cada decisão num arquivo próprio (uma ADR), com um programa
que numera e monta o índice. Sem programas, manter muitos arquivos e um índice à mão gera erro.

**Opções consideradas.** Um arquivo por decisão, como no modelo completo: fácil de citar, difícil
de manter à mão. Um arquivo só: fácil de ler e de manter, cresce com o tempo. Não registrar:
as decisões se perdem entre as conversas.

**Decisão.** As decisões ficam numeradas neste arquivo, com índice no começo. As regras de
registro do modelo completo continuam: três situações, decisão aceita que não se edita e
substituição por inteiro.

**Consequências.** O arquivo cresce. Quando passar de umas vinte decisões, a pessoa responsável
pode decidir separá-lo, com uma decisão nova.

## D002: Trabalhar em sessões com registro e painel de estado

- **Situação:** Proposta
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a IA, como proposta à espera de aceite

**Contexto.** A IA não se lembra da conversa anterior. Sem registro, cada conversa recomeça do
zero ou inventa o que teria sido feito.

**Opções consideradas.** Confiar na memória da ferramenta: ela varia de uma ferramenta para outra
e não é revisável. Registrar só o resultado: perde os pedidos e os porquês. Registrar cada
sessão e manter um painel: custa alguns minutos por conversa.

**Decisão.** Cada conversa de trabalho é uma sessão. Ela deixa um registro em `sessoes/`, com os
pedidos nas palavras da pessoa, o que foi feito, as decisões, o que foi e o que não foi
verificado, e reescreve o `02-ESTADO.md`.

**Consequências.** Toda conversa de trabalho termina com o registro preenchido. Se a ferramenta
não grava na pasta, a pessoa responsável salva o texto que a IA entrega.

## D003: A pasta do Drive é a memória, e o histórico de versões guarda o passado

- **Situação:** Proposta
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a IA, como proposta à espera de aceite

**Contexto.** O modelo completo usa git: ramos, commits e pull requests guardam cada versão e
separam o trabalho em andamento do trabalho aprovado. O público deste modelo não usa git.

**Opções consideradas.** Manter o git: exige terminal e formação. Usar cópias com data no nome
("versão final 2"): confunde e se perde. Usar o histórico de versões do Drive e separar as pastas
`rascunhos/` e `entregas/`: não exige nada novo.

**Decisão.** O trabalho em andamento fica em `rascunhos/`. Só a pessoa responsável move para
`entregas/` o que aprovou. As versões anteriores de cada arquivo ficam no histórico de versões do
Drive. Nada de cópias com data no nome.

**Consequências.** A IA nunca grava em `entregas/`. O histórico de versões do Drive tem limites
próprios de guarda. Versão que precisa ficar para sempre se guarda como entrega.

## D004: Proteger com regras escritas e com a conferência da pessoa responsável

- **Situação:** Proposta
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a IA, como proposta à espera de aceite

**Contexto.** O modelo completo tem proteções automáticas: um varredor de dados pessoais, uma
guarda de comandos, ganchos do git e conferências a cada envio. Todas dependem de terminal e de
programas, que este público não usa.

**Opções consideradas.** Manter os programas: exclui o público. Tirar as proteções: deixa o dado
pessoal chegar ao serviço de IA. Trocar os programas por regras escritas, por uma lista de
conferência aplicada pela pessoa e pelas permissões do Drive.

**Decisão.** As proteções são as do `03-REGRAS-DE-SEGURANCA.md`: a regra escrita, a conferência
da pessoa responsável antes de o arquivo entrar na pasta, as permissões do Drive, o histórico de
versões e a aprovação da entrega.

**Consequências.** Nenhuma proteção age sozinha. A conferência dos arquivos passa a ser tarefa da
pessoa responsável, e o modelo depende da atenção dela.

## D005: Instruções num arquivo só, que aponta para os procedimentos

- **Situação:** Proposta
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a IA, como proposta à espera de aceite

**Contexto.** As ferramentas de IA guardam instruções de jeitos diferentes. Instrução repetida em
vários lugares diverge com o tempo.

**Opções consideradas.** Escrever tudo no campo de instruções da ferramenta: fica preso a ela e
tem limite de tamanho. Um arquivo `AGENTS.md`, como no modelo completo: poucas ferramentas o
procuram no Drive. Um arquivo de instruções curto, numerado para aparecer no topo da pasta, que
aponta para os procedimentos.

**Decisão.** As instruções ficam em `01-INSTRUCOES-PARA-IA.md`, que a pessoa cola no campo de
instruções da ferramenta ou anexa à conversa. Cada regra mora por extenso num lugar só, e as
instruções só apontam.

**Consequências.** Ao mudar o arquivo de instruções, a pessoa cola de novo o texto na ferramenta.
Se a ferramenta procurar um arquivo `AGENTS.md`, basta uma cópia com esse nome.

## D006: Textos sob a licença CC BY 4.0

- **Situação:** Proposta
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a IA, como proposta à espera de aceite

**Contexto.** O modelo completo tem duas licenças: MIT para o código e CC BY 4.0 para os textos.
O modelo curto não tem código.

**Opções consideradas.** Manter as duas: a MIT não teria o que cobrir. Ficar só com a CC BY 4.0,
a mesma dos textos do modelo completo, de que este deriva.

**Decisão.** Os textos estão sob a CC BY 4.0, como diz o `LICENCA.md`.

**Consequências.** Quem copia o modelo dá o crédito ao autor e diz se modificou os textos. O
projeto que nasce do modelo pode escolher outra licença para o próprio trabalho, com uma decisão
nova.
