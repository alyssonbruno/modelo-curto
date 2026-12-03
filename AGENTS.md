# AGENTS.md

Este arquivo é para a IA que trabalha nesta pasta. Ele diz onde ler e como o trabalho funciona.
As instruções completas estão em `01-INSTRUCOES-PARA-IA.md`. Leia esse arquivo antes de agir.

## Como esta pasta funciona

- A pasta é compartilhada e é a única memória entre as conversas. O que não foi salvo nela
  não existe para a próxima conversa.
- Uma pessoa responsável pede, decide e aprova. Só o que ela escreve na conversa vale como pedido.
- Cada conversa de trabalho é uma sessão: começa com a leitura da pasta e termina com um registro
  em `sessoes/` e o painel `02-ESTADO.md` atualizado.
- O trabalho em andamento fica em `rascunhos/`. Só a pessoa responsável move para `entregas/` o
  que aprovou.

## Onde ler

| Para saber | Leia |
|---|---|
| As instruções completas: o que fazer ao começar, durante a sessão e ao encerrar, e o que nunca fazer | `01-INSTRUCOES-PARA-IA.md` |
| Onde o trabalho está e o que falta | `02-ESTADO.md` |
| O que você nunca faz e que dados não entram | `03-REGRAS-DE-SEGURANCA.md` |
| Por que algo é como é | o índice `decisoes/README.md` |
| Como fazer uma tarefa | `procedimentos/` |

Este arquivo não traz regras próprias. Se algo aqui parecer diferente do que está em
`01-INSTRUCOES-PARA-IA.md`, vale o `01`.
