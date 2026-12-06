
data: 27.11.2026
horário: 17:44
Tags: [[Estudo]], [[Programação]]

---

# ENADE - assuntos mais cobrados

Resumo do que mais aparece no ENADE, com foco nos cursos de Computação (Ciência da Computação, Sistemas de Informação, Engenharia de Computação e ADS). Para treinar, use o [[ENADE - questionário de treino]].

> [!warning] Sobre a confiabilidade
> O INEP não publica um ranking oficial de "assuntos que mais caem". O que segue junta três fontes: as **portarias** de cada edição, que listam os conteúdos que podem ser cobrados; **estudos acadêmicos** que classificaram as questões de provas anteriores; e o **padrão das provas já aplicadas**. Os níveis de frequência abaixo são uma estimativa, e a portaria da sua edição é o que vale.

---

## 1. Estrutura da prova

| Parte | Questões | Peso na nota | Tipos |
|---|---|---|---|
| Formação Geral (FG), igual para todos os cursos | 15 objetivas | 25% | Interpretação de texto, gráficos e tabelas, atualidades |
| Componente Específico (CE), próprio de cada área | 31 (30 objetivas + 1 discursiva) | 75% | Situações-problema, estudos de caso, código/pseudocódigo |

> [!info] Formato atualizado (ENADE 2026, bacharelados)
> São 46 questões: 45 objetivas e 1 discursiva. Até 2023 a prova tinha 40 questões (10 de FG, sendo 2 discursivas, e 30 de CE, sendo 3 discursivas), então as provas antigas trazem mais discursivas que a atual. Confira sempre o edital da sua edição. Fonte: [Manual Enade 2026 (UFAPE)](https://ufape.edu.br/sites/default/files/arquivos/Manual%20Enade%202026.pdf).

Formatos de questão objetiva que se repetem:

1. **Resposta única**: um enunciado e cinco alternativas, só uma correta.
2. **Múltiplas asserções**: afirmações I, II, III (às vezes IV) e alternativas do tipo "I e II, apenas".
3. **Asserção-razão**: "I. ... PORQUE II. ...". Você decide se cada uma é verdadeira e se a II justifica a I.
4. **Interpretação**: texto-base, gráfico, tabela, charge ou trecho de código antes da pergunta.

A discursiva pede um texto curto (cerca de 15 a 20 linhas) que trate de **todos** os itens do enunciado (a, b, c...). Deixar um item de fora é o que mais tira pontos.

---

## 2. Formação Geral: temas recorrentes

A portaria lista estes temas como referência para a Formação Geral (a lista muda pouco de uma edição para outra):

- Ética, democracia e cidadania
- Cultura e arte
- Avanços tecnológicos; ciência, tecnologia e sociedade
- Ecologia, biodiversidade e sustentabilidade (ODS da ONU)
- Globalização e geopolítica
- Políticas públicas: educação, saúde, segurança, habitação, saneamento
- Relações de trabalho (precarização, trabalho por aplicativo)
- Responsabilidade social: setor público, privado e terceiro setor
- Sociodiversidade e multiculturalismo; relações étnico-raciais, gênero, povos indígenas
- Tecnologias de informação e comunicação; inclusão e exclusão digital
- Vida urbana e rural; mobilidade
- Violência e direitos humanos

Os mais frequentes nas provas recentes:

| Tema | Frequência | Como costuma aparecer |
|---|---|---|
| Direitos humanos, cidadania e diversidade | Alta | Texto-base sobre minorias, racismo, inclusão e acessibilidade |
| Tecnologia e sociedade (desinformação, IA, dados pessoais, inclusão digital) | Alta | Notícia ou infográfico seguido de asserções |
| Meio ambiente e sustentabilidade | Alta | Mudanças climáticas, lixo eletrônico, ODS |
| Trabalho e economia | Média | Uberização, desemprego, desigualdade de renda |
| Saúde pública e políticas sociais | Média | SUS, vacinação, saneamento |
| Arte e cultura | Média | Obra de arte, poema ou charge para interpretar |
| Leitura de gráficos e tabelas | Alta, cruza com todos os temas | Porcentagem, variação, comparação entre grupos |

> [!tip] Dica para a FG
> A FG mede **leitura crítica** mais do que conhecimento decorado. Quase sempre a resposta está no texto-base. Desconfie de alternativas com "sempre", "nunca", "exclusivamente" e "a única solução".

---

## 3. Componente Específico de Computação

### 3.1 Conteúdos que a portaria costuma listar

- **Fundamentos matemáticos**: lógica, matemática discreta, álgebra linear, cálculo, probabilidade e estatística
- **Algoritmos e programação**: estruturas de dados, análise de complexidade, paradigmas de programação
- **Teoria da computação**: autômatos, linguagens formais, computabilidade, compiladores
- **Sistemas**: arquitetura e organização de computadores, sistemas operacionais, redes, sistemas distribuídos
- **Dados**: bancos de dados, modelagem, SQL
- **Engenharia de software**: processos, requisitos, UML, testes, padrões de projeto
- **Outras áreas**: inteligência artificial, computação gráfica, interação humano-computador, segurança, ética e legislação (LGPD)

### 3.2 Recorrência estimada

Um estudo sobre as provas de Engenharia de Computação de 2014, 2017 e 2019 viu que, dos cerca de 20 conteúdos da portaria, só uns 8 se repetem de uma prova para outra. Vale então concentrar o estudo nesse núcleo.

| Prioridade | Assunto | O que mais cai |
|---|---|---|
| 🔴 Muito alta | **Algoritmos e estruturas de dados** | Pilha, fila, lista, árvore binária de busca e AVL, percursos, ordenação (quick, merge, heap), busca binária, tabelas hash |
| 🔴 Muito alta | **Complexidade de algoritmos** | Notação O, laços aninhados, recursão, melhor e pior caso |
| 🔴 Muito alta | **Banco de dados** | Consulta SQL com JOIN, GROUP BY e HAVING; modelo ER; normalização (1FN, 2FN, 3FN); transações e ACID |
| 🔴 Muito alta | **Engenharia de software** | Scrum e métodos ágeis, requisitos funcionais e não funcionais, diagramas UML, testes (caixa-preta e caixa-branca, valores-limite), padrões de projeto |
| 🟠 Alta | **Redes de computadores** | Modelos OSI e TCP/IP, TCP vs UDP, endereçamento IP e sub-redes, DNS, HTTP, roteamento |
| 🟠 Alta | **Sistemas operacionais** | Processos e threads, escalonamento, deadlock, semáforos e exclusão mútua, memória virtual e paginação |
| 🟠 Alta | **Lógica e matemática discreta** | Equivalências lógicas, negação de condicionais, conjuntos, indução, combinatória |
| 🟠 Alta | **Grafos** | BFS, DFS, Dijkstra, árvore geradora mínima, ordenação topológica |
| 🟠 Alta | **Teoria da computação** | AFD e AFN, expressões regulares, gramáticas livres de contexto, lema do bombeamento, problema da parada |
| 🟡 Média | **Programação orientada a objetos** | Herança, polimorfismo, encapsulamento, interfaces |
| 🟡 Média | **Inteligência artificial** | Busca (A*), aprendizado supervisionado e não supervisionado, overfitting, métricas |
| 🟡 Média | **Segurança da informação** | Criptografia simétrica e assimétrica, hash, assinatura digital, ataques comuns (SQL injection, XSS) |
| 🟡 Média | **Arquitetura de computadores** | Pipeline, hierarquia de memória e cache, representação numérica |
| 🟡 Média | **Ética, LGPD e computação e sociedade** | Costuma aparecer nas discursivas |
| 🟢 Menor | Compiladores, computação gráfica, IHC, sistemas distribuídos, probabilidade | Aparecem, mas com menos questões por prova |

> [!note] Onde o desempenho costuma ser pior
> Um estudo dos resultados do ENADE 2021 de uma universidade federal encontrou notas mais baixas em **Probabilidade, Programação e Banco de Dados**, e mais altas em IA e Teoria da Computação. É um caso só, mas indica onde vale treinar mais.

### 3.3 Como costumam ser as discursivas do CE

- **Algoritmo ou código**: escrever ou corrigir uma função em pseudocódigo e justificar a complexidade.
- **Modelagem**: montar um modelo ER ou uma consulta SQL a partir de um cenário.
- **Projeto ou caso**: propor uma solução técnica para um sistema real (segurança, arquitetura, requisitos) com justificativa.
- **Ética e sociedade**: LGPD, viés em IA, impacto social de uma tecnologia.

---

## 4. Estratégia de estudo

1. **Leia a portaria da sua edição** no site do INEP. Ela diz exatamente o que pode cair.
2. **Resolva as provas anteriores** (cadernos e gabaritos ficam no site do INEP). O estilo muda pouco.
3. **Priorize os assuntos 🔴 e 🟠**, que somam a maior parte das questões do CE.
4. **Treine asserção-razão**: primeiro julgue cada asserção sozinha, depois veja se a II explica a I.
5. **Treine as discursivas escrevendo de verdade**: responda todos os itens, com começo, meio e fim.
6. **Controle o tempo**: são 4 horas para 46 questões, cerca de 4 minutos por objetiva, deixando uns 30 minutos para a discursiva.

---

## Fontes

- [Portaria ENADE (SBC)](https://www.sbc.org.br/wp-content/uploads/2024/07/Portaria_ENADE.pdf)
- [Portaria INEP nº 498/2019](https://www.ica.ufmg.br/wp-content/uploads/2019/06/PORTARIA-N-498-DE-31-DE-MAIO-DE-2019.pdf)
- [Análise das questões do ENADE de Engenharia da Computação (CONEDU 2024)](https://www.editorarealize.com.br/editora/anais/conedu/2024/TRABALHO_COMPLETO_EV200_MD1_ID17755_TB6945_16102024085723.pdf)
- [Relatório de área ENADE 2017, Eng. de Computação (UFC)](https://ec.ufc.br/wp-content/uploads/2023/05/7.-enade-relatorioarea-2017.pdf)
- [Síntese de área ENADE 2023, Eng. de Computação (UFC)](https://ec.ufc.br/wp-content/uploads/2025/04/engenharia-de-computacao-sintese-de-area-enade-2023.pdf)
- [Análise automatizada de dados do ENADE para Ciência da Computação (WEI/SBC)](https://sol.sbc.org.br/index.php/wei/article/view/36239)
- [Classificação de questões do ENADE de Ciência da Computação por tema (UFC, 2018)](https://repositorio.ufc.br/bitstream/riufc/44028/1/2018_eve_psnlima.pdf)
- [Perguntas frequentes ENADE 2022 (UFPB)](https://ufpb.br/cdjp/contents/pdf/enade-2022/perguntas-frequentes.pdf)
- [Caderno de questões ENADE 2018, Formação Geral (UFRRJ)](https://cursos.ufrrj.br/grad/cienciaseconomicas/files/2022/11/Caderno-questoes-ENADE-2018-formacao-geral-31-07-Coordeco-1-1-2.pdf)
- [Relatório de área, Formação Geral (UFMA)](https://portalpadrao.ufma.br/pi/enade-ufma/relatorios-de-area/2021/FormacaoGeralDesempenhoLinguistico.pdf/@@download/file/FormacaoGeralDesempenhoLinguistico.pdf)
