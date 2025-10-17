Log de Prompts - Atividade "DIV x SPAN + LLMs"
Este arquivo documenta todos os prompts enviados aos LLMs durante a execução da atividade, conforme o roteiro proposto.

Dupla: Mauryan

Pessoa A (Gerador): Utilizou o LLM #1 (Gemini).

Pessoa B (Revisor): Utilizou o LLM #2 (ChatGPT).

Passo 1: Geração Base (Pessoa A, LLM #1 - Gemini)
Data: 15 de Outubro de 2025

1.1. Geração da Definição (Prompt 1)
Hora: 19:30

Prompt Enviado: Explique, em até 4 linhas, a diferença entre elementos block-level e inline-level, com 2 exemplos reais de cada e quando usar DIV e SPAN.

Resumo da Resposta: O LLM #1 gerou uma explicação concisa e correta, diferenciando block (nova linha, largura total) de inline (fluxo contínuo, largura do conteúdo) e forneceu os exemplos solicitados.

1.2. Geração da Página Mínima (Prompt 2)
Hora: 19:40

Prompt Enviado: Gere uma página mínima sobre “DIV x SPAN”: 3 cartões organizados com DIV (block) e textos/ícones com SPAN (inline). Use HTML semântico, CSS externo e comentários no código. Sem frameworks.

Resumo da Resposta: Foram gerados os arquivos index.html e style.css. O HTML usou tags <main> e <article> corretamente, e o CSS usou display: flex para organizar os cartões. O código estava bem comentado.

1.3. Evidenciando o Box Model (Prompt 3)
Hora: 19:55

Prompt Enviado: Ajuste o CSS para evidenciar content/padding/border/margin com cores e bordas. Explique em 3 linhas como cada camada afeta o layout.

Resumo da Resposta: O LLM #1 alterou o CSS de forma eficaz, usando cores de fundo e bordas distintas para cada camada do box model, tornando o conceito visualmente claro. A explicação textual foi precisa.

Passo 2: Replicação e Melhoria (Pessoa B, LLM #2 - ChatGPT)
Data: 16 de Outubro de 2025

2.1. Replicação dos Prompts 1-3
Hora: 10:00 - 10:20

Prompts Enviados: Os mesmos Prompts 1, 2 e 3 foram executados no LLM #2.

Resumo da Resposta: O LLM #2 gerou resultados muito similares. As principais diferenças notadas foram:

HTML: Preferiu usar <section> em vez de <article> para os cartões.

CSS: Utilizou uma paleta de cores diferente e especificou uma font-family mais genérica. Os comentários eram um pouco menos detalhados que os do LLM #1.

A visualização do Box Model foi funcional, mas com cores diferentes das geradas pelo Gemini.

2.2. Melhoria - Explicando inline-block (Prompt 4)
Hora: 10:30


Prompt Enviado: Adicione uma nova seção ao index.htmlcom um<h2>'O poder do inline-block' e um parágrafo explicando comodisplay: inline-block permite definir width e height em um elemento sem quebrar a linha, combinando o melhor dos dois mundos. 

Resumo da Resposta: O LLM #2 adicionou o trecho de código HTML com a explicação solicitada, de forma clara e correta.

2.3. Melhoria - Aplicando inline-block (Prompt 5)
Hora: 10:40


Prompt Enviado: No style.css, altere os <span>com a classe.highlightpara usardisplay: inline-block, com widthde 150px,heightde 40px etext-align: center, para demonstrar a aplicação de dimensões. 

Resumo da Resposta: O modelo adicionou as regras CSS, demonstrando visualmente que o <span>, agora como inline-block, respeitava as dimensões width e height sem pular para uma nova linha.

2.4. Melhoria - Comparativo Lado a Lado (Prompt 6)
Hora: 10:55

Prompt Enviado: Crie uma nova seção no HTML com um título e duas caixas lado a lado. A primeira caixa deve conter 3 divscom a classe.blocoe a segunda, 3spanscom a classe.linha, para comparar visualmente como eles se empilham ou ficam em linha por padrão. 

Resumo da Resposta: O LLM #2 gerou a estrutura HTML e o CSS básico necessário. O resultado foi uma seção clara que mostrava 3 caixas azuis empilhadas (as divs) e 3 caixas vermelhas em sequência na mesma linha (os spans).

Passo 3: Bugs e Correções (Trabalho em Dupla)
Data: 16 de Outubro de 2025

3.1. Depuração Guiada (Prompt 7)
Hora: 14:00

LLM Utilizado: Gemini (LLM #1) foi escolhido para a tarefa de depuração.

Prompt Enviado: Analise este CSS que contém 4 problemas intencionais: um widthaplicado a umspanpuramente inline, umamarginvertical ineficaz em umspan inline, um seletor de descendência errado (.container .cardquando deveria ser.card-container > .card), e divsse tornandoinlinepor umdisplay: inline-flex aplicado ao seletor errado. Encontre, liste e corrija os 4 erros, explicando cada correção. 


Resumo da Resposta: O LLM #1 identificou corretamente todos os quatro problemas.  Ele gerou uma lista explicando cada erro conceitual (ex: "margin-top/bottom não afeta elementos inline") e, em seguida, forneceu o bloco de código CSS completo com todas as correções aplicadas e comentadas, validando a sua capacidade de depuração.



GEMINI PRO: 

Data/Hora: 16/10/2025, 19:30


Prompt Enviado: Explique, em até 4 linhas, a diferença entre elementos block-level e inline-level, com 2 exemplos reais de cada e quando usar DIV e SPAN. 

Resumo da Resposta: O LLM gerou uma explicação textual precisa e dentro do limite de linhas. Definiu block-level (ocupa largura total, quebra linha) e inline-level (ocupa só o conteúdo, não quebra linha), exemplificando com <h1>/<p> e <a>/<strong> respectivamente.

1.2. Geração da Página Mínima (Prompt 2)
LLM: Gemini (LLM #1)

Data/Hora: 16/10/2025, 19:40

Prompt Enviado: Gere uma página mínima sobre “DIV x SPAN”: 3 cartões organizados com DIV (block) e textos/ícones com SPAN (inline). Use HTML semântico, CSS externo e comentários no código. Sem frameworks. 

Resumo da Resposta: Foram gerados os arquivos index.html e style.css. O HTML utilizou tags semânticas (<main>, <article>) e o CSS organizou os cartões com display: flex. Os comentários no código eram claros e didáticos.

1.3. Evidenciando o Box Model (Prompt 3)
LLM: Gemini (LLM #1)

Data/Hora: 16/10/2025, 19:55

Prompt Enviado: Ajuste o CSS para evidenciar content/padding/border/margin com cores e bordas. Explique em 3 linhas como cada camada afeta o layout. 

Resumo da Resposta: O modelo alterou o style.css para colorir cada camada do Box Model nos cartões, tornando a visualização muito clara. A explicação textual sobre o papel de cada camada foi entregue corretamente.

Passo 2: Replicação e Melhoria (Pessoa B, LLM #2 - Claude)
2.1. Explicando inline-block (Prompt 4)
LLM: Claude (LLM #2)

Data/Hora: 16/10/2025, 20:00


Prompt Enviado: No index.html, adicione uma nova seção com um <h2>'O poder do inline-block' e um parágrafo explicando comodisplay: inline-block permite definir width e height em um elemento sem quebrar a linha, combinando o melhor dos dois mundos. 

Resumo da Resposta: O LLM #2 gerou o trecho de HTML solicitado com uma explicação clara e funcional sobre as propriedades do inline-block.

2.2. Aplicando inline-block no <span> (Prompt 5)
LLM: Claude (LLM #2)

Data/Hora: 16/10/2025, 20:15


Prompt Enviado: No style.css, modifique o estilo do <span>com a classe.highlightpara que ele tenhadisplay: inline-block, um widthde 150px etext-align: center. 

Resumo da Resposta: O modelo aplicou as regras CSS corretamente. O resultado foi um <span> que permanecia na linha, mas agora respeitava as dimensões de largura e alinhamento de texto, como um bloco.

Passo 3: Depuração Guiada (Revisão em Dupla)
3.1. Encontrando e Corrigindo Bugs (Prompt 7)
LLM: Gemini (LLM #1, escolhido para a depuração)

Data/Hora: 16/10/2025, 20:20

Prompt Enviado: Analise este CSS. Ele contém 4 problemas: width aplicado a um seletor .itemque é umspan inline; um seletor de descendência errado (div > .card); divs empilhando quando deveriam estar em linha por causa de um flex-direction: column indesejado; e uma unidade de medida inválida (margin: 20pX). Encontre, liste e corrija os 4 erros, explicando cada correção. 

Resumo da Resposta: O LLM identificou todos os 4 erros com precisão. Para cada um, ele:

Explicou por que width não funciona em display: inline e sugeriu inline-block.

Corrigiu o seletor div > .card para .card-container > .card para ser mais específico.

Identificou e removeu a regra flex-direction: column que causava o empilhamento.

Corrigiu a unidade pX para px na propriedade margin. A resposta incluiu um bloco de código CSS completo com todas as correções aplicadas.

