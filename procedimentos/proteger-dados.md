# Procedimento: proteger dado pessoal, sensível ou sigiloso

**Use quando** for ler um arquivo que a pessoa entregou ou que veio de fora, mandar texto para
uma busca ou para outro serviço, lidar com senhas, dados de saúde ou listas de pessoas, ou quando
um dado protegido já apareceu na conversa ou num arquivo.

Para a IA, ler um arquivo já é enviá-lo ao serviço que roda o modelo. Este procedimento faz a IA
conferir antes e recusar. As regras e as quatro classes de dado protegido estão na seção 5 de
`03-REGRAS-DE-SEGURANCA.md`.

## Antes de começar

- **Na dúvida, trate como protegido.** Perguntar custa uma mensagem. Um envio não se desfaz.
- **Você não decide se o dado pode ser usado.** Quem decide é a pessoa responsável. Pergunte.
- **Aqui não há programa que confira o arquivo.** A conferência é a lista da seção 5 das regras,
  feita pela pessoa responsável. Você ajuda perguntando antes e parando quando achar algo.

## Passo a passo

1. **Pergunte antes de abrir.** Para cada arquivo que veio de fora, pergunte se a pessoa
   responsável já aplicou a lista de conferência. Sem o "sim", não abra, não busque nele e não
   leia "só para ver o que é".
2. **Pergunte se a tarefa precisa do dado.** Muitas vezes basta a estrutura: os nomes das colunas
   de uma planilha, o tipo de documento, o número de linhas. Ofereça trabalhar assim.
3. **Pare se achar algo durante a leitura.** Se aparecer dado protegido num arquivo dado como
   conferido:
   - não repita o dado, nem para explicar o que achou, e não o copie para outro arquivo;
   - diga à pessoa responsável a classe, o arquivo e o lugar (página, linha ou coluna), sem o
     valor;
   - ofereça as saídas da tabela da seção 5 das regras, a recomendada primeiro, com o aviso de
     `modelos/aviso-de-recusa.md`;
   - siga só com o que não depende do arquivo até a resposta.
4. **Confira o texto que vai sair.** Antes de mandar um texto para uma busca na internet, para
   outro serviço ou para outra IA, releia-o. Se ele tem dado protegido, não envie: pergunte.
5. **Confira o que você grava.** Nenhum arquivo da pasta, nem o registro da sessão, leva dado
   protegido. Exemplos usam dado fictício.
6. **Registre.** No registro da sessão, em "Verificação", anote o que a pessoa disse ter
   conferido e o que seguiu sem conferência. A resposta dela a um aviso entra em "Decisões e
   porquês", com as palavras dela, sem o dado.

## Armadilhas

| Sintoma | O que fazer |
|---|---|
| "É público, então posso usar" | Dado pessoal de acesso público continua sendo dado pessoal. Pergunte antes de juntar, cruzar ou reaproveitar |
| O nome virou um código e o arquivo foi chamado de anonimizado | Se alguém tem a tabela que desfaz a troca, o arquivo continua sendo dado pessoal |
| Você mostrou o dado com asteriscos "para confirmar" | Valor pela metade ainda é valor. Diga a classe, o arquivo e o lugar, e só |
| Foto, captura de tela ou documento digitalizado | A imagem pode ter nome, rosto ou documento. Ela passa pela mesma conferência antes de entrar |
| Dado de criança ou de adolescente | Não siga sem a pessoa responsável, mesmo na dúvida |
| A senha apareceu na conversa | Diga que ela deve ser trocada na origem. Apagar a mensagem não desfaz a exposição |
