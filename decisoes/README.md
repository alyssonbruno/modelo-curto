# Decisões

Esta pasta guarda as decisões importantes do projeto, uma por arquivo: as que custam caro
desfazer, ou que alguém questionaria ao chegar. Cada uma diz o que se decidiu, por quê e o que
muda. Quem chega depois descobre aqui por que o trabalho é como é e o que vale hoje.

## Índice

| Nº | Decisão | Situação |
|---|---|---|
| D001 | [Registrar cada decisão num arquivo, na pasta `decisoes/`](D001-uma-decisao-por-arquivo.md) | Aceita |
| D002 | [Trabalhar em sessões com registro e painel de estado](D002-sessoes-com-registro-e-painel.md) | Aceita |
| D003 | [A pasta é a memória, e o histórico de versões guarda o passado](D003-a-pasta-e-a-memoria.md) | Aceita |
| D004 | [Proteger com regras escritas e com a conferência da pessoa responsável](D004-regras-escritas-e-conferencia.md) | Aceita |
| D005 | [Instruções num arquivo só, que aponta para os procedimentos](D005-instrucoes-num-arquivo-so.md) | Substituída pela D007 |
| D006 | [Textos sob a licença CC BY 4.0](D006-licenca-cc-by-4-0.md) | Aceita |
| D007 | [Instruções completas no `01-INSTRUCOES-PARA-IA.md`, e o `AGENTS.md` só aponta para elas](D007-instrucoes-no-01-e-agents-aponta.md) | Aceita |

Atualize esta tabela a cada decisão nova e a cada mudança de situação. Só valem as decisões de
situação `Aceita`.

## Como registrar uma decisão

- **Vira decisão aqui:** trocar de ferramenta, mudar o formato dos arquivos, a organização das
  pastas, o processo de trabalho, a licença, o público do trabalho.
- **Fica só no registro da sessão:** escolhas pequenas, como o nome de um arquivo, e o que se
  desfaz sem custo.
- **Quem decide é a pessoa responsável.** A IA propõe com a situação `Proposta`, mostra a decisão
  e as consequências e pergunta se a pessoa aceita. Só depois do "sim" a situação vira `Aceita`.
- **Proposta recusada se reescreve** com o que a pessoa decidiu, no mesmo arquivo. Se nada a
  substitui, a pessoa decide se o arquivo sai da pasta.
- **Decisão `Aceita` não se edita.** Para mudá-la, registre uma decisão nova que a substitua por
  inteiro e repita nela o que continua valendo. Na antiga, troque só a situação para
  `Substituída pela D00N`.
- **Uma decisão por arquivo**, com o próximo número livre. Copie `modelos/decisao.md` para esta
  pasta com o nome `D00N-titulo-curto.md` (minúsculas, sem acento e com hífens) e acrescente a
  linha no índice acima.
