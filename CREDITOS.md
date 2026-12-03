# Créditos

Este arquivo diz de quem são as ideias e os formatos que este modelo usa. Ele resume os créditos
do [modelo completo](https://github.com/alyssonbruno/modelo), de onde vêm as fontes e as datas de
conferência. Fica aqui só o que o modelo curto ainda usa.

As ideias de terceiros foram escritas com palavras próprias, sem copiar nem traduzir o texto das
fontes.

## Ideias e formatos de terceiros

| Ideia | Autores | Ano | Fonte | Como entra aqui |
|---|---|---|---|---|
| Registro de decisão: um texto curto e numerado por decisão, guardado com o projeto | Michael Nygard | 2011 | [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) | Um arquivo por decisão na pasta `decisoes/` e a regra de não apagar a decisão substituída |
| Modelo de registro de decisão com opções consideradas e prós e contras | Oliver Kopp, Anita Armbruster e Olaf Zimmermann | 2017 a 2024 | [Markdown Architectural Decision Records (MADR)](https://adr.github.io/madr/) | A parte "Opções consideradas" de cada decisão |
| Caderno de laboratório em projeto computacional: registro datado do que se fez, do que se concluiu e das ideias para depois | William Stafford Noble | 2009 | [A Quick Guide to Organizing Computational Biology Projects](https://doi.org/10.1371/journal.pcbi.1000424), PLoS Computational Biology 5(7): e1000424 | O registro de sessão |
| Regras de registro para o caderno de laboratório de quem trabalha no computador | Santiago Schnell | 2015 | [Ten Simple Rules for a Computational Biologist's Laboratory Notebook](https://doi.org/10.1371/journal.pcbi.1004385), PLoS Computational Biology 11(9): e1004385 | A data e o contexto em cada registro, e o registro que não se apaga |
| Arquivo de instruções para agentes, em Markdown, na raiz do projeto | Esforço conjunto de várias empresas, mantido pela Agentic AI Foundation, da Linux Foundation | 2025 | [agents.md](https://agents.md/) | O `AGENTS.md` na raiz, que aponta para `01-INSTRUCOES-PARA-IA.md` |
| Formato aberto de skills: um procedimento por pasta, com a descrição de quando usar | Desenvolvido pela Anthropic e mantido pelo projeto Agent Skills | 2025 | [Agent Skills: especificação](https://agentskills.io/specification) | Só a ideia: um procedimento por arquivo, que começa por "Use quando" |
| Recomendações para quem escreve skills | Projeto Agent Skills | 2025 e 2026 | [Best practices for skill creators](https://agentskills.io/skill-creation/best-practices) | O comentário de `modelos/procedimento.md`: partir de uma tarefa feita de verdade e escrever só o que a IA erraria |
| Cada informação num lugar só, com os outros lugares apontando para ele | David Thomas e Andrew Hunt | 2019 | [The Pragmatic Programmer, 20th Anniversary Edition](https://pragprog.com/titles/tpp20/the-pragmatic-programmer-20th-anniversary-edition/) | Só a ideia: cada regra mora por extenso num lugar só |
| Origem do termo "injeção de prompt" | Simon Willison, a partir de exemplos de Riley Goodside | 2022 | [Prompt injection attacks against GPT-3](https://simonwillison.net/2022/Sep/12/prompt-injection/) | Só a ideia: conteúdo de fora é só informação |
| A combinação de dados privados, conteúdo não confiável e canal de saída | Simon Willison | 2025 | [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) | Só a ideia: tirar uma das três capacidades (seção 4 das regras de segurança) |
| Riscos de aplicações com modelos de linguagem: injeção de prompt e agência excessiva | OWASP GenAI Security Project | 2026 | [LLM01:2026 Prompt Injection](https://genai.owasp.org/llm2026/llm012026-prompt-injection/) e [LLM03:2026 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/) | Só em paráfrase: proteção em camadas, confirmação antes do irreversível e acesso mínimo |
| Princípio do privilégio mínimo | Jerome H. Saltzer e Michael D. Schroeder | 1975 | [The Protection of Information in Computer Systems](https://doi.org/10.1109/PROC.1975.9939), Proceedings of the IEEE, v. 63, n. 9 | Só a ideia: acesso mínimo (seção 6 das regras de segurança) |
| Referencial de gestão de risco de IA | NIST | 2023 | [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](https://doi.org/10.6028/NIST.AI.100-1), NIST AI 100-1 | A supervisão humana como parte da gestão do risco |
| Técnicas de linguagem simples | República Federativa do Brasil | 2025 | [Lei nº 15.263, de 14 de novembro de 2025](https://www.planalto.gov.br/ccivil_03/_ato2023-2026/2025/lei/l15263.htm) | As técnicas de `procedimentos/escrever-claro.md`, menos as duas que o procedimento acrescenta |
| Regras de estilo contra clichês de texto gerado | Projeto labctl, da iximiuz Labs | Sem data no arquivo | [General Style Guides](https://raw.githubusercontent.com/iximiuz/labctl/main/skills/authoring/rules/general-style-guides.md) | Só a ideia, em três linhas da tabela de clichês: "X, não Y", o travessão e "não é só X, é Y" |
| Definições de dado pessoal e de dado pessoal sensível | República Federativa do Brasil | 2018 | [Lei nº 13.709, de 14 de agosto de 2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/L13709compilado.htm) (Lei Geral de Proteção de Dados Pessoais) | As classes de dado protegido (seção 5 das regras de segurança) |
| Declaração de uso de IA num trabalho, com a pessoa respondendo pelo conteúdo | International Committee of Medical Journal Editors (ICMJE) | 2026 | [Recommendations for the Conduct, Reporting, Editing, and Publication of Scholarly Work in Medical Journals](https://www.icmje.org/recommendations/) | Só a ideia: `modelos/nota-de-uso-de-ia.md` |

## Práticas do autor do modelo

Estas práticas nasceram em projetos do autor, feitos com apoio de IA, e não têm autor externo:

- três situações para uma decisão, com substituição por inteiro;
- sessão com registro e painel de estado;
- decisões perguntadas na conversa, com opções, a recomendada primeiro;
- marcas de conferência de fontes (`[conferido]`, `[localizado]`, `[inferência]`);
- o pedido literal no registro, e "verificado" separado de "não verificado";
- revisão por quem não escreveu, com achados em três níveis;
- oito etapas de planejamento, com um ponto de controle em cada uma;
- nota fiel de uso de IA.

As oito etapas, as perguntas de conferência de uma fonte e os modelos de nota de uso de IA vêm do
material de um curso do autor, de 2026. As referências desse material estão no `CREDITOS.md` do
modelo completo.

## Como este modelo foi feito

O modelo curto foi escrito por uma IA, a partir do modelo completo, a pedido do autor, que revisa
e responde pelo resultado. O que a sessão fez e o que ficou sem conferir está em `sessoes/`.
