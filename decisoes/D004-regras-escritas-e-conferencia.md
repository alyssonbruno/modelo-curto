# D004: Proteger com regras escritas e com a conferência da pessoa responsável

- **Situação:** Aceita
- **Data:** 2026-12-03
- **Sessão:** 2026-12-03-01-criacao-do-modelo-curto
- **Quem decidiu:** proposta pela IA e aceita pela pessoa responsável com o pedido "aceito
  todas, menos a 1", registrado no registro da sessão

**Contexto.** O modelo completo tem proteções automáticas: um varredor de dados pessoais, uma
guarda de comandos, ganchos do git e conferências a cada envio. Todas dependem de terminal e de
programas, que este público não usa.

**Opções consideradas.** Manter os programas: exclui o público. Tirar as proteções: deixa o dado
pessoal chegar ao serviço de IA. Trocar os programas por regras escritas, por uma lista de
conferência aplicada pela pessoa e pelas permissões de acesso à pasta.

**Decisão.** As proteções são as do `03-REGRAS-DE-SEGURANCA.md`: a regra escrita, a conferência
da pessoa responsável antes de o arquivo entrar na pasta, as permissões de acesso à pasta, o
histórico de versões e a aprovação da entrega.

**Consequências.** Nenhuma proteção age sozinha. A conferência dos arquivos passa a ser tarefa da
pessoa responsável, e o modelo depende da atenção dela.
