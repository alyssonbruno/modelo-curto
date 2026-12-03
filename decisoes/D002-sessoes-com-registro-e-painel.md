# D002: Trabalhar em sessões com registro e painel de estado

- **Situação:** Aceita
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** proposta pela IA e aceita pela pessoa responsável com o pedido "aceito
  todas, menos a 1", registrado no registro da sessão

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
