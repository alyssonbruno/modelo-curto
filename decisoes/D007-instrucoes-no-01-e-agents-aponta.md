# D007: Instruções completas no `01-INSTRUCOES-PARA-IA.md`, e o `AGENTS.md` só aponta para elas

- **Situação:** Aceita
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** a pessoa responsável, com o pedido "Deixe o 01-INSTRUCOES-PARA-IA.md deixe o
  AGENTS apenas como uma explicação para a IA de onde ela lê e como deve funcionar e que os
  detalhes está no 01-", registrado no registro da sessão

**Contexto.** A D005 pôs as instruções inteiras no `AGENTS.md`. Com isso, o arquivo de instruções
deixou de aparecer em ordem com os outros arquivos numerados da raiz. O nome `AGENTS.md` continua
útil, porque várias ferramentas de IA o procuram sozinhas quando a pasta é aberta no computador.

**Opções consideradas.** Manter tudo no `AGENTS.md`, como na D005: o arquivo principal sai da
ordem numerada. Voltar a ter só o `01-INSTRUCOES-PARA-IA.md`: a ferramenta que procura o
`AGENTS.md` não acha nada. Dois arquivos com o mesmo texto: o texto diverge. O
`01-INSTRUCOES-PARA-IA.md` com as instruções completas e um `AGENTS.md` curto, sem regras
próprias, que diz onde ler, como a pasta funciona e que os detalhes estão no `01`.

**Decisão.** As instruções completas ficam no `01-INSTRUCOES-PARA-IA.md`, que a pessoa cola no
campo de instruções da ferramenta ou anexa à conversa. O `AGENTS.md` explica à IA onde ler e como
a pasta funciona e manda abrir o `01`. Continua valendo o que a D005 dizia: cada regra mora por
extenso num lugar só, e os outros arquivos só apontam.

**Consequências.** São dois arquivos de entrada, mas só o `01` tem regras. Se os dois parecerem
dizer coisas diferentes, vale o `01`, e o `AGENTS.md` diz isso. Ao mudar o `01`, a pessoa cola de
novo o texto na ferramenta. O `AGENTS.md` só muda quando mudarem os arquivos da raiz ou o jeito
de trabalhar da pasta.
