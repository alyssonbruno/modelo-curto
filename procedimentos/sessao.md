# Procedimento: abrir, registrar e encerrar uma sessão

**Use quando** for começar um trabalho que cria ou muda arquivos, retomar um trabalho, registrar
um pedido, uma decisão ou uma entrega, ou encerrar a conversa de trabalho.

A IA não leva memória de uma conversa para a outra. A próxima só sabe o que esta salvou na pasta:
o registro da sessão, que conta o que foi pedido, feito e decidido, e o painel `02-ESTADO.md`,
que mostra onde o projeto está. Este procedimento é o passo a passo.

## Antes de começar

- Abra sessão para todo trabalho que muda arquivos. Para só responder a uma pergunta, não abra.
- Escreva o registro durante a conversa, a cada pedido e a cada entrega. Registro escrito de
  memória no fim perde pedidos e ganha detalhes que não aconteceram.
- Dado pessoal, senha e conteúdo sigiloso não entram no registro (`03-REGRAS-DE-SEGURANCA.md`).

## Abrir

1. Leia, nesta ordem: o `02-ESTADO.md`, o registro mais recente de `sessoes/` e o índice
   `decisoes/README.md`. Só valem as decisões de situação `Aceita`. Abra o arquivo de uma decisão
   quando a tarefa tocar no assunto dela. Se um arquivo de `decisoes/` não estiver no índice, ou
   estiver com outra situação, avise a pessoa responsável.
2. Faça à pessoa responsável as perguntas que o registro anterior e o painel marcaram
   "(perguntar)". A resposta pode mudar o que você faria.
3. Dê um nome à sessão: a data, o número da sessão no dia e o tema, em minúsculas e com hífens.
   Exemplo: `2026-12-03-01-glossario-do-guia`. Olhe os nomes de `sessoes/` para achar o próximo
   número do dia.
4. Crie o registro em `sessoes/` com esse nome, a partir de `modelos/registro-de-sessao.md`, e
   preencha logo "Participantes", "Pedidos", "Objetivo" e "Contexto herdado".

Se a conversa anterior ficou sem encerrar, é uma retomada. Não abra outra sessão: leia o registro
dela inteiro, confira na pasta o que de fato foi salvo, anote a retomada em "Contexto herdado" e
continue.

## Durante

5. **Pedidos.** Cada pedido entra em "Pedidos" assim que chega, com as palavras da pessoa, em
   citação (`>`), na ordem de chegada. Não resuma e não corrija. Corte um trecho longo com `[…]`.
   Troque dado pessoal ou senha por `[omitido: motivo]`.
6. **Decisões.** O que cabe à pessoa responsável vira pergunta, com as opções, a recomendada
   primeiro e a consequência de cada uma. Junte as perguntas para esperar uma vez só. Registre em
   "Decisões e porquês" a pergunta, as opções e a resposta com as palavras dela. A escolha que é
   sua (nomes, organização) entra marcada "(escolha da IA)", com o porquê. Decisão importante vai
   também para um arquivo novo em `decisoes/`, com a linha no índice.
7. **Entregas.** O trabalho fica em `rascunhos/`. A cada entrega pequena, atualize "O que foi
   feito" e "Em andamento".
8. **Verificação.** Ao conferir algo, anote em "Verificado" o que conferiu, como e o resultado,
   com a contagem quando houver ("os 12 links abrem"). O que não conferiu vai para "Não
   verificado", com o motivo.
9. **Problemas.** Erro, bloqueio ou surpresa entra em "Problemas e lições" quando acontece.

## Encerrar

10. Complete o registro. Nenhuma seção fica com a instrução do modelo. "Em andamento" diz só
    "Nada.", e seção vazia diz "Nenhum." ou "Nenhuma.". Leve para "Pendências" o que ficou
    combinado só na conversa, cada item com o responsável.
11. Reescreva o `02-ESTADO.md` como retrato de agora:
    - a data e o nome do registro desta sessão na linha "Última atualização";
    - o que funciona e está verificado, e o que está incompleto ou sem conferência;
    - as pendências abertas, cada uma com o responsável: saem as resolvidas, ficam as que
      continuam e entram as novas, inclusive as "(perguntar)";
    - nenhum relato do que a sessão fez, que é assunto do registro.

    O painel cabe numa tela. Se passar disso, apague o que deixou de ser verdade.
12. Mude a situação do registro para `encerrada` e confira a lista:
    - [ ] Nenhuma instrução do modelo sobrou no registro.
    - [ ] "Em andamento" diz "Nada.".
    - [ ] "Verificado" e "Não verificado" dizem a verdade.
    - [ ] O painel cita esta sessão na linha "Última atualização".
    - [ ] Os arquivos novos estão em `rascunhos/` ou na pasta do trabalho, nunca em `entregas/`.
13. Diga à pessoa responsável o que está pronto para revisão. Quem aprova e move para
    `entregas/` é ela.

Se você não consegue gravar na pasta, entregue o registro e o painel inteiros na conversa, cada
um com o nome e a pasta, para a pessoa salvar.

## Armadilhas

| Sintoma | O que fazer |
|---|---|
| "Verificado" sem dizer como, ou com base numa conferência anterior à última mudança | Confira de novo e anote como. O que não foi conferido vai para "Não verificado" |
| Numa conversa nova, você escreve no registro o que acha que fez | Reconstrua só do que está salvo na pasta. O resto, pergunte à pessoa responsável |
| "Isso fica para depois" sem linha em "Pendências" | A próxima conversa não lê esta. Escreva a pendência na hora, com o responsável |
| O painel cresce a cada sessão, com parágrafos datados | Reescreva em vez de acrescentar. O histórico é dos registros |
| "Pedidos" diz "a pessoa pediu um glossário" | Copie o texto dela |
| As perguntas "(perguntar)" ficaram para o fim | A resposta pode obrigar a refazer o trabalho. Elas vêm no passo 2 |
| O registro de uma sessão antiga foi reescrito | O registro guarda o que aconteceu. O erro achado depois se anota no registro da sessão que o achou |
