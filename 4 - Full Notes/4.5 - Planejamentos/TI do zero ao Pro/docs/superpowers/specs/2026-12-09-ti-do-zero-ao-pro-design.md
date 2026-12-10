# Desenho — Curso independente TI do zero ao Pro

## Intenção

Criar no vault Notas-IA um curso de autoestudo em português para quem começa em TI, baseado na estrutura pública atual do curso TI do zero ao Pro da EBAC. O curso deve explicar os temas com texto próprio, exemplos, exercícios corrigidos, projetos e referências de documentação confiável.

O usuário pediu a versão completa e confirmou que a organização deve seguir o formato real da EBAC: uma fase comum e, depois, cinco especializações, das quais a pessoa escolhe uma. A página pública consultada em 09.12.2026 apresenta a Fase 1 como uma introdução de aproximadamente dois meses e a Fase 2 como uma especialização de 8–12 meses. Ela lista cinco caminhos profissionais: Analista de Dados, Cientista de Dados, Engenheiro de Qualidade de Software, Desenvolvedor Full Stack Python e Desenvolvedor Full Stack Java. O usuário também pediu algumas imagens; serão cinco diagramas vetoriais originais, embutidos nas notas mais relacionadas.

## Público e resultado esperado

- Pessoa iniciante, sem exigir experiência prévia em programação.
- Ao terminar a fase comum, consegue explicar as diferenças entre dados, desenvolvimento e QA e escolher uma das cinco carreiras.
- Ao terminar uma especialização, consegue demonstrar o aprendizado por meio de um projeto documentado e apresentar limites, decisões e próximos passos.
- O curso funciona como notas de estudo e prática no Obsidian; não oferece tutoria, certificado, garantia de emprego nem vínculo com a EBAC.

## Abordagens consideradas

1. **Estrutura fiel com escolha de carreira — escolhida pelo usuário.** Uma fase comum seguida por cinco trilhas completas e independentes. Todas as trilhas ficam disponíveis, mas a ordem recomendada orienta o estudante a escolher uma depois da fase comum. Mantém a progressão e o escopo público da EBAC sem transformar as cinco profissões em pré-requisitos umas das outras.
2. **Trilha única obrigatória.** Reunir os conteúdos das cinco especializações numa sequência longa. Abrange os mesmos assuntos, mas elimina a escolha de carreira e altera a estrutura que o usuário pediu para seguir.

## Organização curricular de referência

### Fase 1 — Base comum e exploração

1. Pensamento computacional e lógica de programação: algoritmo, decomposição, variáveis, tipos, condicionais, repetição, funções, listas e dicionários com Portugol; transição conceitual para Python e Java; atividade de conversão de temperatura.
2. Exploração das áreas: fundamentos de dados e ciclo de análise; noções de front-end, HTML, CSS, navegador e HTTP; back-end, API, SQL/NoSQL e servidor; integração full stack; fundamentos de QA, testes manuais, Cypress, práticas ágeis e Shift Left.
3. Atividades de experimentação que permitam comparar tarefas e preferências das cinco carreiras antes da escolha.

### Fase 2 — Cinco caminhos de especialização

#### Analista de Dados

Fundamentos de análise e BI; papéis e ciclo de vida dos dados; formatos e armazenamento; qualidade, governança, métricas e KPIs; lógica e automação com Python, ETL/ELT e Git; estatística descritiva e inferencial; Python para coleta, limpeza, transformação, estatística e visualização; Excel e Google Sheets; Power BI, Power Query, modelo dimensional, DAX, publicação, storytelling, IA assistiva, Metabase e Qlik; SQL relacional e consultas; práticas de BI no ambiente corporativo, LGPD, stakeholders, Agile, projetos e preparação de portfólio; infraestrutura com Pentaho/Apache Hop, automação low-code, cloud e big data.

#### Cientista de Dados

Fundamentos de ciência de dados e ML; Python e estruturas de dados; Git/GitHub, storytelling e visualização; análise exploratória, pré-processamento, outliers e desbalanceamento; estatística e probabilidade; regressão linear e logística, Naive Bayes e árvores; consultas e análise em SQL/BI; agrupamento e segmentação; validação cruzada, regularização, seleção de variáveis e PCA; ensembles, XGBoost e introdução crítica a modelos de linguagem. O percurso fecha com projeto de ponta a ponta que explicita pergunta, dados, preparação, escolha do modelo, avaliação e limitações.

#### Engenheiro de Qualidade de Software (QA)

Papel de QA, qualidade e garantia; ciclo de desenvolvimento, princípios e pirâmide de testes, níveis/tipos/técnicas, critérios de aceitação, Gherkin, análise de risco, MVP e trabalho ágil; testes exploratórios, mobile, API e contrato; automação com Cypress, JavaScript e Selenium; fundamentos de TDD; CI/CD, Docker e DevOps; testes de desempenho; integração com bancos SQL/NoSQL; segurança com escopo autorizado e referência OWASP; métricas, relatórios, carreira e projeto final de e-commerce.

#### Desenvolvedor Full Stack Python

Fundamentos da web; HTML/CSS/JavaScript; Git/GitHub; lógica, POO, HTTP e APIs; design responsivo, BEM, Sass, Bootstrap e Tailwind; React e fundamentos de Next.js; testes, qualidade, cloud e DevOps. Base Python para iniciantes; Linux e ambiente de execução; PostgreSQL, índices, consultas, algoritmos, programação assíncrona, geradores, testes e colaboração; Django, ORM, formulários, views, APIs REST, autenticação, Docker e CI/CD. SQL é incluído como base de persistência. Os módulos avançados de ferramenta precisam indicar a versão da documentação consultada.

#### Desenvolvedor Full Stack Java

Fundamentos da web e front-end compartilhados com a rota Python; Java, JDK e IDE; variáveis, tipos, fluxo, coleções, orientação a objetos, interfaces, herança e Git; composição, padrões de projeto, inversão de controle e injeção de dependência; testes unitários, TDD, genéricos, anotações, reflexão, lambdas e streams; entidades, repositórios, SQL, DDL/DML, índices, restrições, chaves, testes de integração, ORM/JPA e MongoDB; Maven/Gradle, aplicações web, servidores, Spring Boot e microsserviços. A página também apresenta uma extensão de back-end Java com algoritmos e exercícios de desenho de sistemas, mantida como avançada/opcional.

## Formato pedagógico proposto

Cada módulo terá: objetivos de aprendizagem; explicação autoral em linguagem simples; exemplo trabalhado; vocabulário essencial; prática guiada; exercício independente com resposta comentada; critério de autoavaliação; projeto ou entrega quando fizer sentido; referências oficiais para aprofundamento. O texto principal será escrito em português do Brasil. Termos de ferramentas permanecem com o nome original e recebem explicação na primeira ocorrência.

O projeto final de cada caminho será próprio, com dados fictícios ou abertos e escopo seguro. Exemplos de aplicação: diagnóstico e painel para Dados; modelo preditivo avaliado com honestidade para Ciência de Dados; plano, casos e automação de QA para um e-commerce de demonstração; aplicação web com Django para Full Stack Python; API de vendas com Spring Boot para Full Stack Java.

Os visuais serão arquivos SVG locais, sem logotipos de terceiros e com texto editável no próprio SVG. Os cinco temas planejados são: mapa geral das trilhas; ciclo de dados; fluxo de aprendizagem de máquina; ciclo de desenvolvimento com QA; comunicação cliente-servidor. Serão salvos em `4 - Full Notes/4.1 imagens/` e incorporados com embeds Obsidian nas notas correspondentes.

## Pesquisa e fontes de referência

A grade da EBAC é a referência para a ordem e os temas; ela não será reproduzida como material didático. Explicações, exemplos, exercícios e projetos serão redigidos do zero. Para atualizar conceitos e ferramentas, priorizar documentação oficial e padrões de referência:

- [EBAC — TI do zero ao Pro, programa público do curso](https://ebaconline.com.br/it-start)
- [Python — tutorial oficial](https://docs.python.org/3/tutorial/)
- [MDN — trilha de desenvolvimento web](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- [GitHub Docs — repositórios e colaboração](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)
- [React — Quick Start](https://react.dev/learn)
- [Next.js — documentação do App Router](https://nextjs.org/docs/app)
- [Django — documentação e tutorial](https://docs.djangoproject.com/en/5.2/)
- [Java — tutoriais oficiais Dev.java](https://dev.java/learn/)
- [Spring Boot — primeira aplicação](https://docs.spring.io/spring-boot/tutorial/first-application/)
- [PostgreSQL — tutorial SQL](https://www.postgresql.org/docs/current/tutorial.html)
- [Microsoft Learn — preparar, modelar e usar DAX no Power BI](https://learn.microsoft.com/en-us/training/paths/prepare-data-power-bi/), [modelar dados](https://learn.microsoft.com/en-us/training/paths/model-data-power-bi/) e [usar DAX](https://learn.microsoft.com/en-us/training/paths/dax-power-bi/)
- [pandas — guia do usuário](https://pandas.pydata.org/docs/user_guide/)
- [scikit-learn — início e validação de modelos](https://scikit-learn.org/stable/getting_started.html) e [validação cruzada](https://scikit-learn.org/stable/modules/cross_validation.html)
- [ISTQB — programa Foundation CTFL](https://www.istqb.org/certifications/ctfl/)
- [Cypress — tipos de testes](https://docs.cypress.io/app/core-concepts/testing-types)
- [Selenium — WebDriver](https://www.selenium.dev/documentation/webdriver/), [Appium — início rápido](https://appium.io/docs/en/latest/quickstart/) e [JMeter — primeiros passos](https://jmeter.apache.org/usermanual/get-started)
- [OWASP — Web Security Testing Guide estável](https://wstg.owasp.org/stable/)
- [Docker — primeiros passos com contêineres](https://docs.docker.com/learn/paths/get-started-with-docker-containers/)
- [Apache Hop — guia inicial](https://hop.apache.org/manual/latest/getting-started/), [n8n — documentação](https://docs.n8n.io/) e [Azure Data Factory — introdução](https://learn.microsoft.com/en-us/azure/data-factory/introduction)
- [Apache Spark — início com PySpark](https://spark.apache.org/docs/latest/api/python/getting_started/index.html), [XGBoost — início](https://xgboost.readthedocs.io/en/stable/get_started.html), [Metabase — aprender](https://www.metabase.com/learn) e [Qlik Sense — tutorial](https://help.qlik.com/en-US/cloud-services/Subsystems/Hub/Content/Sense_Hub/Tutorials/introduction-beginning-with-basics.htm)
- [Manual comunitário do Portugol Studio 2.0](https://diegopn.github.io/potoo-site/manual/portugol/)
- [GitHub Actions — visão geral](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [Scrum Guide — versão oficial](https://scrumguides.org/scrum-guide.html)
- [ANPD — perguntas frequentes sobre a LGPD](https://www.gov.br/anpd/pt-br/acesso-a-informacao/perguntas-frequentes/perguntas-frequentes) e [Lei 13.709/2018, texto compilado](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm)

O Context7 foi usado para localizar conteúdo da documentação oficial de Python; as referências resultantes serão tratadas como documentação de apoio e conferidas na página oficial antes de fixar detalhes de versão.

## Restrições e limites

- Preservar a arquitetura da grade pública consultada em 09.12.2026; registrar a data da pesquisa e rever links/nomes de produtos quando a documentação mudar.
- Incluir todas as cinco trilhas no vault, mas indicar que são alternativas de especialização, conforme a confirmação do usuário.
- Não reproduzir apostilas, aulas, textos promocionais, provas, exemplos ou materiais proprietários da EBAC.
- Não afirmar que as notas equivalem a certificado, mentoria, empregabilidade ou resultado de contratação do curso original.
- Evitar dados pessoais reais nos exercícios; usar dados fictícios/abertos e tratar LGPD como tema de estudo, com referência à fonte oficial.
- Guardar o planejamento em `4 - Full Notes/4.5 - Planejamentos/TI do zero ao Pro/` e o curso em `4 - Full Notes/TI do zero ao Pro/`.
- Salvar imagens do curso em `4 - Full Notes/4.1 imagens/` e incorporá-las na nota relacionada por embed Obsidian.
- Toda nota de estudo final usará o cabeçalho padrão do vault, as tags existentes `[[Estudo]]` e `[[Programação]]`, e links a partir dos índices correspondentes.

## Questões deixadas ao planejamento

- Definir a divisão final em notas para que módulos extensos sejam navegáveis e tenham exercícios com correção.
- Construir uma matriz tema → fonte → módulo para mostrar que cada área da grade foi pesquisada.
- Dimensionar o material para autoestudo; a duração oficial serve de referência de percurso, não promessa de equivalência em horas.
- Fazer uma revisão final dos links internos, cabeçalhos, tags, índices e cobertura dos cinco caminhos.

## Referência de origem

- Página consultada: [https://ebaconline.com.br/it-start](https://ebaconline.com.br/it-start)
- Consulta e confirmação da estrutura pelo usuário: 09.12.2026.
