# Modelo curto para trabalhar com IA generativa

Esta pasta é um molde para trabalhar com uma ferramenta de inteligência artificial (IA)
generativa num projeto de texto, de pesquisa, de documentos ou de planilhas. Ela foi feita para
morar numa pasta compartilhada e para ser usada por quem não é da área de tecnologia. Não é preciso
programar, instalar nada nem usar terminal.

Ela é a versão curta do [modelo completo](https://github.com/alyssonbruno/modelo), que guarda o
trabalho num repositório git e confere tudo com programas. Aqui ficam as mesmas ideias, sem as
automações. Quem confere é você, com a ajuda de regras escritas.

## O que este modelo resolve

A IA não se lembra da conversa anterior. O que não foi salvo na pasta se perde. O modelo
responde com quatro peças:

- **Instruções num lugar só.** O arquivo `01-INSTRUCOES-PARA-IA.md` diz à IA onde ler cada
  coisa e o que ela nunca faz. O `AGENTS.md` é um resumo curto que aponta para ele. Esse nome
  segue um formato aberto, que várias ferramentas de IA procuram sozinhas.
- **Procedimentos escritos.** Cada arquivo da pasta `procedimentos/` ensina uma tarefa, passo a
  passo.
- **Memória na pasta.** Cada conversa de trabalho deixa um registro em `sessoes/` e atualiza o
  painel `02-ESTADO.md`. Cada decisão importante ganha um arquivo na pasta `decisoes/`.
- **Regras de segurança.** O arquivo `03-REGRAS-DE-SEGURANCA.md` diz o que a IA nunca faz, o que
  ela só faz com a sua confirmação e que dados não entram na pasta.

## O que vem dentro

```text
00-LEIA-ME.md                este arquivo, para você
AGENTS.md                    para a IA: onde ler e como a pasta funciona
01-INSTRUCOES-PARA-IA.md     as instruções completas para a IA
02-ESTADO.md                 o painel: onde o trabalho está e o que falta
03-REGRAS-DE-SEGURANCA.md    o que a IA nunca faz e que dados não entram
decisoes/                    as decisões do projeto, uma por arquivo, com o índice no README.md
procedimentos/               um passo a passo por arquivo
modelos/                     formulários prontos para copiar
sessoes/                     um registro por conversa de trabalho
fontes/                      a tabela das fontes consultadas
recebidos/                   material que veio de fora, já conferido por você
rascunhos/                   o trabalho em andamento
entregas/                    as versões finais, aprovadas por você
README.md                    a apresentação na página do GitHub (pode apagar na sua pasta)
CREDITOS.md e LICENCA.md     autores das ideias e licença dos textos
```

## Como começar

1. **Leve a pasta ao lugar onde a equipe guarda os arquivos.** Descompacte o arquivo ZIP no seu
   computador e envie a pasta inteira ao serviço de armazenamento que o projeto usa. Prefira um
   serviço que guarde o histórico de versões de cada arquivo. Dê à pasta o nome do seu projeto.
2. **Feche o compartilhamento.** Compartilhe a pasta só com quem trabalha no projeto. Nunca use
   "qualquer pessoa com o link".
3. **Apresente a pasta à IA.** Copie o texto de `01-INSTRUCOES-PARA-IA.md` para o campo de
   instruções personalizadas da sua ferramenta (o projeto, o Gem, o GPT personalizado ou o
   equivalente) e dê a ela acesso à pasta. Se a ferramenta não tem esse campo, anexe os arquivos
   `01` a `03` e o `decisoes/README.md` no começo de cada conversa. O `AGENTS.md` não precisa ser colado: ele serve à
   ferramenta que abre a pasta e procura esse nome sozinha.
4. **Faça a primeira sessão.** Abra uma conversa e escreva: "Leia as instruções. Vamos adaptar o
   modelo ao meu projeto." A IA segue o procedimento `procedimentos/sessao.md`, pergunta o que
   precisa saber e propõe as mudanças: o painel passa a descrever o seu projeto, as pastas do seu
   trabalho entram no mapa e você diz quais decisões da pasta `decisoes/` valem para você.
5. **Daí em diante, cada conversa de trabalho é uma sessão**, com começo, objetivo e fim.

Os arquivos estão em Markdown (`.md`): texto simples com marcas leves, como `#` para título e
`|` para tabela. Você pode mantê-los assim ou convertê-los no formato de documento do serviço
que guarda a pasta. O modelo funciona nos dois formatos, desde que os nomes dos arquivos fiquem os
mesmos.

## Como é uma sessão

1. **Ler.** A IA lê o painel, o último registro de sessão e as decisões.
2. **Perguntar.** Ela faz logo as perguntas que ficaram marcadas "(perguntar)".
3. **Trabalhar.** O trabalho em andamento fica em `rascunhos/`. O que cabe a você decidir chega
   como pergunta, com opções.
4. **Encerrar.** A IA preenche o registro da sessão e reescreve o painel.
5. **Aprovar.** Você revisa e move para `entregas/` o que está pronto. A IA nunca faz isso.

## A sua parte

Algumas tarefas são só suas, porque nenhum programa as faz por você aqui:

- **Conferir o que entra na pasta.** Antes de pôr um arquivo em `recebidos/`, veja se ele traz
  dado pessoal, dado de saúde, senha ou conteúdo sigiloso. A lista está em
  `03-REGRAS-DE-SEGURANCA.md`.
- **Salvar o que a IA não consegue gravar.** Muitas ferramentas leem a pasta e não escrevem nela.
  Nesse caso, a IA entrega o texto completo de cada arquivo, com o nome e a pasta, e você salva.
- **Decidir.** Aceitar ou recusar as decisões, os critérios e as entregas.
- **Aprovar a entrega.** Só você move um arquivo para `entregas/`.

## O que mudou em relação ao modelo completo

| No modelo completo | Aqui |
|---|---|
| Repositório git, ramos e pull requests | Uma pasta compartilhada. O histórico de versões do serviço onde ela mora guarda as versões anteriores, e a pasta `entregas/` faz o papel do ramo principal |
| Programas que abrem e encerram a sessão | O procedimento `sessao.md` e o modelo de registro, preenchidos à mão |
| ADRs, uma por arquivo, com ferramenta e índice | Uma decisão por arquivo na pasta `decisoes/`, com o índice mantido à mão no `README.md` dela |
| Varredor automático de dados pessoais | Uma lista de conferência que você aplica antes de pôr o arquivo na pasta |
| Ganchos do git, guarda de comandos, verificações e integração contínua | Saíram. Ficaram as regras escritas, as permissões de acesso à pasta e a sua revisão |
| Skills de ambiente Python, de git e de PDF | Saíram. As ferramentas de IA leem PDF sozinhas, e os editores de texto exportam PDF |

## Créditos e licença

As ideias usadas aqui têm autores, listados em `CREDITOS.md`. Os textos estão sob a licença
CC BY 4.0, explicada em `LICENCA.md`.
