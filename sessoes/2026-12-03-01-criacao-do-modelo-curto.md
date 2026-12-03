# Sessão 2026-12-03-01: criação do modelo curto

- **Data:** 2026-12-03
- **Situação:** encerrada
- **Sessão anterior:** nenhuma (primeira sessão do modelo curto)
- **Participantes:** o autor do modelo (pessoa responsável) e o Claude Code, agente de IA da
  Anthropic, numa sessão em nuvem
- **Ferramenta grava na pasta:** não (a pasta foi montada fora da pasta compartilhada, entregue em
  ZIP e depois gravada no repositório `alyssonbruno/modelo-curto`)

## Pedidos

1. > Criamos o modelo padrão de repositórios para uso de IA Generativa, é o modelo com o qual
   > este repositório anexado foi construído, mas ele é o modelo completo e robusto; Vamos criar o
   > modelo curto, a ideia é que este modelo não more no Github, mas seja usado no Google Drive,
   > por pessoas que são de fora da área da TI; aproveite as ideias mas retire as automações do
   > github e checks feitos em python.
2. > substitua o conteúdo do repositório modelo-curto
3. > crie o README.md apontando para o 00-LEIA-ME
4. > e crie a instrução principal AGENTS.md
5. > Deixe o 01-INSTRUCOES-PARA-IA.md deixe o AGENTS apenas como uma explicação para a IA de onde
   > ela lê e como deve funcionar e que os detalhes está no 01-
6. > mostre as decisões D0001 a D0006
7. > aceito todas, menos a 1, separe no diretório decisoes, com o indice das decisões no
   > readme.md, um arquivo por decisão; retire o nome do Drive, fale apenas a pasta genericamente;

## Objetivo

Montar uma pasta compartilhada com as ideias do modelo completo, sem git, sem integração contínua
e sem programas, escrita para quem não é da área de tecnologia. O pedido 1 citava o Google Drive.
O pedido 7 tirou o nome do serviço do modelo.

## Contexto herdado

O modelo completo foi lido no repositório público `alyssonbruno/modelo`: o README, as instruções,
os documentos de processo (proteções, contornos sem terminal, adoção), o painel, o modelo de
registro e as skills de sessão, decisões, proteção de dados, pesquisa, escrita, revisão e
planejamento, com os anexos usados aqui.

## O que foi feito

- `00-LEIA-ME.md`: o que é o modelo, como levá-lo à pasta do projeto, a parte da pessoa
  responsável e o que mudou em relação ao modelo completo.
- `01-INSTRUCOES-PARA-IA.md`: as instruções completas para a IA, para colar nas instruções da
  ferramenta. O pedido 4 o renomeou para `AGENTS.md`, e o pedido 5 o trouxe de volta.
- `AGENTS.md`: um resumo para a IA, sem regras próprias, que diz onde ler, como a pasta funciona e
  que os detalhes estão no `01-INSTRUCOES-PARA-IA.md` (pedido 5).
- `README.md`: a apresentação na página do GitHub, que aponta para o `00-LEIA-ME.md`.
- O conteúdo do repositório `alyssonbruno/modelo-curto` foi trocado por esta pasta, por pull
  request, que a pessoa responsável aprovou.
- `02-ESTADO.md` e `03-REGRAS-DE-SEGURANCA.md`.
- `decisoes/`: as decisões D001 a D007, uma por arquivo, com o índice e as regras de registro no
  `README.md` da pasta (pedido 7). Elas nasceram num arquivo só, o `04-DECISOES.md`, que saiu.
- `procedimentos/`: sessão, proteção de dados, pesquisa com fontes, escrita simples, revisão e
  planejamento.
- `modelos/`: registro de sessão, decisão, ficha do projeto, nota de uso de IA, aviso de recusa,
  relatório de revisão e procedimento novo.
- `fontes/fontes.md`, os avisos das pastas `recebidos/`, `rascunhos/` e `entregas/`, o
  `CREDITOS.md` e o `LICENCA.md`.
- O nome do serviço saiu de todos os arquivos (pedido 7). Eles falam da pasta compartilhada, do
  serviço onde ela mora e do histórico de versões da pasta.

O que saiu do modelo completo: git, ramos e pull requests, os programas de sessão, de decisão e
de índice, o varredor de dados, a guarda de comandos, os ganchos, as verificações, os testes, a
integração contínua e as skills de ambiente Python, de git e de PDF.

## Em andamento

Nada.

## Decisões e porquês

- (pedido da pessoa responsável, pedido 7) A pessoa aceitou a D002, a D003, a D004 e a D006 e
  recusou a D001, que punha todas as decisões num arquivo só. Como a D001 ainda era proposta, ela
  foi reescrita com o que a pessoa decidiu: uma decisão por arquivo, na pasta `decisoes/`, com o
  índice no `README.md` dessa pasta.
- (escolha da IA) As regras de registro ficaram no `decisoes/README.md`, junto do índice, e o
  formulário de uma decisão nova foi para `modelos/decisao.md`, ao lado dos outros formulários.
- (escolha da IA) O `README.md` de `decisoes/` ganhou uma regra para a proposta recusada: ela se
  reescreve com o que a pessoa decidiu. O modelo não previa esse caso.
- (pedido da pessoa responsável, pedido 7) O nome do serviço saiu também das decisões já aceitas
  (D005 e D007) e das que foram aceitas agora (D003 e D004). Na D005, só a expressão "No Drive"
  virou "Na pasta". O sentido das decisões não mudou.
- (escolha da IA) Os arquivos da raiz levam número (`00` a `03`) para aparecerem em ordem na
  pasta.
- (pedido da pessoa responsável, pedido 4) As instruções principais foram para o `AGENTS.md`, por
  renomeação do `01-INSTRUCOES-PARA-IA.md`. A D005 passou a `Aceita`.
- (pedido da pessoa responsável, pedido 5) As instruções completas voltaram ao
  `01-INSTRUCOES-PARA-IA.md`, e o `AGENTS.md` virou um resumo que aponta para ele. Como a D005 já
  estava aceita, ela não foi editada: a D007 a substitui.
- (escolha da IA) O `AGENTS.md` não repete nenhuma regra e diz que, em caso de diferença, vale o
  `01`. Assim os dois arquivos não divergem.
- (escolha da IA) As pastas `rascunhos/` e `entregas/`, com o histórico de versões da pasta,
  fazem o papel dos ramos e do merge (D003).
- (escolha da IA) O varredor de dados virou a lista de conferência da seção 5 das regras de
  segurança, aplicada pela pessoa responsável antes de o arquivo entrar na pasta (D004).
- (escolha da IA) Os arquivos ficaram em Markdown, com a nota de que podem virar documentos no
  formato do serviço que guarda a pasta.
- (pedido da pessoa responsável, pedido 2) A cópia mestra do modelo curto fica no repositório
  `alyssonbruno/modelo-curto`, de onde se baixa o ZIP.
- (escolha da IA) O `README.md` da raiz só apresenta o modelo e aponta para o `00-LEIA-ME.md`, que
  continua sendo o texto para a pessoa. O `00-LEIA-ME.md` diz que ele pode ser apagado da pasta.

## Verificação

**Verificado**

- Busca por "Drive" e por "Google" em todos os arquivos: só sobram as citações literais dos
  pedidos 1 e 7, neste registro, e as frases deste registro que explicam a mudança.
- Busca por `04-DECISOES` em todos os arquivos: só sobra este registro.
- Busca por travessão e meia-risca em todos os arquivos: nenhuma ocorrência.
- Busca por ponto e vírgula entre palavras em minúsculas: só nas citações literais dos pedidos.
- Cada arquivo de `decisoes/` está no índice do `README.md` da pasta, com a mesma situação.
- As linhas de `CREDITOS.md` foram copiadas do `CREDITOS.md` do modelo completo, que registra as
  conferências das fontes em 2 e 3 de dezembro de 2026.

**Não verificado**

- O modelo não foi usado numa sessão real, numa pasta compartilhada, com uma ferramenta de IA.
- O envio da pasta a um serviço de armazenamento e a conversão de `.md` em documento desse
  serviço não foram testados.
- Os links externos não foram abertos de novo nesta sessão.

## Problemas e lições

- A IA renomeou o arquivo de instruções no pedido 4 sem perguntar se a pessoa responsável queria
  trocar o arquivo ou só criar o `AGENTS.md`. O pedido 5 desfez a escolha. Lição: quando um pedido
  admite duas leituras com efeitos diferentes na pasta, perguntar antes.

## Pendências

- [ ] (responsável) Revisar e aprovar o pull request da separação das decisões.
- [ ] (responsável) Testar o modelo numa sessão real, com a ferramenta que o público vai usar.

## Como desfazer

Nenhuma ação fora da pasta.
