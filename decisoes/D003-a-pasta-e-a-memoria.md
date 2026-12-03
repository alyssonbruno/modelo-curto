# D003: A pasta é a memória, e o histórico de versões guarda o passado

- **Situação:** Aceita
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** proposta pela IA e aceita pela pessoa responsável com o pedido "aceito
  todas, menos a 1", registrado no registro da sessão

**Contexto.** O modelo completo usa git: ramos, commits e pull requests guardam cada versão e
separam o trabalho em andamento do trabalho aprovado. O público deste modelo não usa git.

**Opções consideradas.** Manter o git: exige terminal e formação. Usar cópias com data no nome
("versão final 2"): confunde e se perde. Usar o histórico de versões do serviço onde a pasta
mora e separar as pastas `rascunhos/` e `entregas/`: não exige nada novo.

**Decisão.** O trabalho em andamento fica em `rascunhos/`. Só a pessoa responsável move para
`entregas/` o que aprovou. As versões anteriores de cada arquivo ficam no histórico de versões do
serviço onde a pasta mora. Nada de cópias com data no nome.

**Consequências.** A IA nunca grava em `entregas/`. O histórico de versões tem limites próprios
de guarda, que variam de um serviço para outro. Versão que precisa ficar para sempre se guarda
como entrega.
