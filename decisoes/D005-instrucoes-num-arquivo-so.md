# D005: Instruções num arquivo só, que aponta para os procedimentos

- **Situação:** Substituída pela D007
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a pessoa responsável, com o pedido "crie a instrução principal AGENTS.md",
  registrado no registro da sessão

**Contexto.** As ferramentas de IA guardam instruções de jeitos diferentes. Instrução repetida em
vários lugares diverge com o tempo.

**Opções consideradas.** Escrever tudo no campo de instruções da ferramenta: fica preso a ela e
tem limite de tamanho. Um arquivo numerado, `01-INSTRUCOES-PARA-IA.md`, para aparecer no topo da
pasta: foi a primeira proposta, trocada pelo pedido da pessoa responsável. O `AGENTS.md`, como no
modelo completo: é um formato aberto, que várias ferramentas procuram sozinhas quando a pasta é
aberta no computador. Manter os dois arquivos: o texto se repetiria e divergiria.

**Decisão.** As instruções principais ficam no `AGENTS.md`, na raiz da pasta. A pessoa cola o
texto dele no campo de instruções da ferramenta, ou o anexa à conversa. Cada regra mora por
extenso num lugar só, e o `AGENTS.md` só aponta.

**Consequências.** Ao mudar o `AGENTS.md`, a pessoa cola de novo o texto na ferramenta. Na pasta,
o `AGENTS.md` aparece depois dos arquivos numerados, e o `00-LEIA-ME.md` diz que ele é a porta de
entrada da IA.
