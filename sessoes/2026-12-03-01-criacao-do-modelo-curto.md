# Sessão 2026-12-03-01: criação do modelo curto

- **Data:** 2026-12-03
- **Situação:** encerrada
- **Sessão anterior:** nenhuma (primeira sessão do modelo curto)
- **Participantes:** o autor do modelo (pessoa responsável) e o Claude Code, agente de IA da
  Anthropic, numa sessão em nuvem
- **Ferramenta grava na pasta:** não (a pasta foi montada fora do Drive e entregue em ZIP)

## Pedidos

1. > Criamos o modelo padrão de repositórios para uso de IA Generativa, é o modelo com o qual
   > este repositório anexado foi construído, mas ele é o modelo completo e robusto; Vamos criar o
   > modelo curto, a ideia é que este modelo não more no Github, mas seja usado no Google Drive,
   > por pessoas que são de fora da área da TI; aproveite as ideias mas retire as automações do
   > github e checks feitos em python.

## Objetivo

Montar uma pasta para o Google Drive com as ideias do modelo completo, sem git, sem integração
contínua e sem programas, escrita para quem não é da área de tecnologia.

## Contexto herdado

O modelo completo foi lido no repositório público `alyssonbruno/modelo`: o README, as instruções,
os documentos de processo (proteções, contornos sem terminal, adoção), o painel, o modelo de
registro e as skills de sessão, decisões, proteção de dados, pesquisa, escrita, revisão e
planejamento, com os anexos usados aqui.

## O que foi feito

- `00-LEIA-ME.md`: o que é o modelo, como levá-lo ao Drive, a parte da pessoa responsável e o que
  mudou em relação ao modelo completo.
- `01-INSTRUCOES-PARA-IA.md`: a porta de entrada da IA, para colar nas instruções da ferramenta.
- `02-ESTADO.md`, `03-REGRAS-DE-SEGURANCA.md` e `04-DECISOES.md`, com as decisões D001 a D006.
- `procedimentos/`: sessão, proteção de dados, pesquisa com fontes, escrita simples, revisão e
  planejamento.
- `modelos/`: registro de sessão, ficha do projeto, nota de uso de IA, aviso de recusa,
  relatório de revisão e procedimento novo.
- `fontes/fontes.md`, os avisos das pastas `recebidos/`, `rascunhos/` e `entregas/`, o
  `CREDITOS.md` e o `LICENCA.md`.

O que saiu do modelo completo: git, ramos e pull requests, os programas de sessão, de decisão e
de índice, o varredor de dados, a guarda de comandos, os ganchos, as verificações, os testes, a
integração contínua e as skills de ambiente Python, de git e de PDF.

## Em andamento

Nada.

## Decisões e porquês

- (escolha da IA) As decisões ficam num arquivo só, e as seis primeiras estão como `Proposta`,
  porque a pessoa responsável ainda não as aceitou.
- (escolha da IA) Os arquivos da raiz levam número (`00` a `04`) para aparecerem em ordem no
  Drive.
- (escolha da IA) O arquivo de instruções se chama `01-INSTRUCOES-PARA-IA.md` em vez de
  `AGENTS.md`, porque poucas ferramentas procuram esse nome no Drive. A D005 explica.
- (escolha da IA) As pastas `rascunhos/` e `entregas/`, com o histórico de versões do Drive,
  fazem o papel dos ramos e do merge (D003).
- (escolha da IA) O varredor de dados virou a lista de conferência da seção 5 das regras de
  segurança, aplicada pela pessoa responsável antes de o arquivo entrar na pasta (D004).
- (escolha da IA) Os arquivos ficaram em Markdown, com a nota de que podem virar Documentos
  Google.
- (escolha da IA) O modelo não foi gravado no repositório `alyssonbruno/modelo-curto` nem no
  Drive, porque o pedido diz que ele não mora no GitHub e não diz em que Drive ele mora. A pasta
  foi entregue em ZIP.

## Verificação

**Verificado**

- Busca por travessão e meia-risca em todos os arquivos: nenhuma ocorrência.
- Busca por ponto e vírgula entre palavras em minúsculas: nenhuma ocorrência.
- Cada caminho de arquivo citado entre crases foi comparado com os arquivos da pasta: todos
  existem, menos `rascunhos/ficha-do-projeto.md`, que é criado pelo procedimento de planejamento.
- As linhas de `CREDITOS.md` foram copiadas do `CREDITOS.md` do modelo completo, que registra as
  conferências das fontes em 2 e 3 de dezembro de 2026.

**Não verificado**

- O modelo não foi usado numa sessão real, no Drive, com uma ferramenta de IA.
- O envio de pasta ao Drive e a conversão de `.md` em Documento Google não foram testados.
- Os links externos não foram abertos de novo nesta sessão.

## Problemas e lições

Nenhum.

## Pendências

- [ ] (responsável) Aceitar, recusar ou mudar as decisões D001 a D006. (perguntar)
- [ ] (responsável) Dizer onde mora a cópia mestra do modelo curto (qual Drive, ou o repositório
  `modelo-curto`). (perguntar)
- [ ] (responsável) Testar o modelo numa sessão real, com a ferramenta que o público vai usar.

## Como desfazer

Nenhuma ação fora da pasta.
