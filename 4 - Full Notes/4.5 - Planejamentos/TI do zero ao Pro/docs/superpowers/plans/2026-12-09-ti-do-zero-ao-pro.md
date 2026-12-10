# Plano de implementação — Curso completo TI do zero ao Pro

> **Para quem executar:** aplicar a skill `superpowers:executing-plans` task a task, adaptando verificação para conteúdo editorial em Obsidian. Não criar testes de software para notas.

**Objetivo:** criar no vault um curso autoral de autoestudo que cubra a fase comum e as cinco especializações públicas do TI do zero ao Pro, preservando a regra de escolher uma especialização após a base.

**Arquitetura:** uma nota inicial de navegação, duas notas da Fase 1, uma base web compartilhada pelas carreiras de desenvolvimento e notas agrupadas por etapa para cada uma das cinco especializações. Cada módulo terá explicação, exemplo, prática, exercício com resposta comentada, projeto quando couber e referências da documentação consultada. Cinco diagramas SVG originais reforçarão os conceitos de fluxo e serão embutidos nas notas relacionadas.

**Stack:** Obsidian Flavored Markdown, wikilinks internos, referências externas em Markdown e o cabeçalho padrão do vault.

**Especificação:** [2026-12-09-ti-do-zero-ao-pro-design.md](../specs/2026-12-09-ti-do-zero-ao-pro-design.md)

## Restrições globais

- Preservar a arquitetura da grade pública consultada em 09.12.2026: fase comum e cinco trilhas alternativas.
- Incluir todas as cinco trilhas no vault, mas indicar que são alternativas de especialização; o estudante escolhe uma depois da Fase 1.
- Não reproduzir apostilas, aulas, textos promocionais, provas, exemplos ou materiais proprietários da EBAC.
- Escrever o conteúdo em português do Brasil e redigir explicações, exemplos, exercícios e projetos do zero.
- Não afirmar que as notas equivalem a certificado, mentoria, empregabilidade ou resultado de contratação do curso original.
- Evitar dados pessoais reais nos exercícios; usar dados fictícios/abertos e referenciar fontes oficiais para temas legais e segurança.
- Salvar as notas do curso em `4 - Full Notes/TI do zero ao Pro/` e incluí-las em `3 - Indexes/Estudo.md` e `3 - Indexes/Programação.md`, em ordem alfabética.
- Cada nota final começa com uma linha em branco e contém `data`, `horário` e `Tags: [[Estudo]], [[Programação]]`, seguidos por `---` e o título.
- Planejamento e rascunhos ficam dentro de `4 - Full Notes/4.5 - Planejamentos/TI do zero ao Pro/`; não criar temporários na raiz do vault.
- A duração de aproximadamente dois meses para a base e 8–12 meses para uma especialização serve como referência da página da EBAC, não como promessa de duração desta versão.

## Review Focus

- **Estrutura da rota:** a nota inicial precisa separar base comum de escolha de carreira e deixar explícitas as cinco alternativas. Conferir nas tarefas 1 e 7.
- **Cobertura da grade:** todo tema do programa público precisa aparecer em uma seção, exercício ou projeto autoral. Conferir em cada tarefa de produção e na tarefa 7.
- **Prática verificável:** cada módulo precisa conter pelo menos uma atividade independente e resposta comentada, não só definições. Conferir em cada tarefa de produção.
- **Ferramentas sujeitas a mudanças:** conceitos permanecem separados de instruções específicas de versão; links de ferramentas precisam apontar para documentação oficial atual. Conferir em cada nota e na tarefa 7.
- **Precisão e limites:** métricas estatísticas, LGPD, segurança, IA e alegações de carreira devem ser explicadas com limites claros e fontes primárias. Conferir nas tarefas 3, 4 e 7.

## Arquivos do curso

Todos os arquivos abaixo serão criados dentro de `4 - Full Notes/TI do zero ao Pro/`.

1. `00 - Comece aqui.md` — orientação, ordem de estudo, regra de escolha da trilha, mapa e avaliação geral.
2. `01 - Fase 1 - Pensamento computacional e lógica.md` — Portugol, algoritmos, estruturas, transição entre linguagens e atividade de conversão.
3. `02 - Fase 1 - Exploração das áreas de TI.md` — Dados, Front-end, Back-end, Full Stack e QA, com atividades comparáveis.
4. `03 - Fase 2 - Analista de Dados - Base e ferramentas.md` — fundamentos de dados/BI, métricas, automação, estatística, Python e planilhas.
5. `04 - Fase 2 - Analista de Dados - BI e entrega.md` — Power BI, SQL, prática corporativa, LGPD, infraestrutura, portfólio e projeto final.
6. `05 - Fase 2 - Cientista de Dados - Fundamentos e preparação.md` — ciência de dados, Python, Git, descoberta, estatística e preparação para ML.
7. `06 - Fase 2 - Cientista de Dados - Modelos e projeto.md` — regressões, Bayes, árvores, clustering, validação, PCA, ensembles, XGBoost, modelos de linguagem e projeto.
8. `07 - Fase 2 - Qualidade de Software - Fundamentos e estratégia.md` — papel de QA, ciclo de vida, princípios, técnicas, critérios, risco, Gherkin e testes exploratórios.
9. `08 - Fase 2 - Qualidade de Software - Automação e integrações.md` — JavaScript, Cypress, Selenium, API/contrato, mobile, bancos e desempenho.
10. `09 - Fase 2 - Qualidade de Software - DevOps e projeto.md` — Docker, CI/CD, segurança, métricas, carreira e projeto de e-commerce.
11. `10 - Fase 2 - Base web compartilhada.md` — HTML, CSS, JavaScript, HTTP, Git, responsividade, frameworks CSS, React, Next.js, testes, cloud, DevOps, PWA e micro frontends.
12. `11 - Fase 2 - Full Stack Python - Python e ambiente.md` — Python básico, Linux, servidor, PostgreSQL, índices, desempenho, async, geradores, algoritmos e Git.
13. `12 - Fase 2 - Full Stack Python - Django e APIs.md` — Django, ORM, formulários, views, concorrência, WSGI, HTTPX, REST, serialização e autenticação.
14. `13 - Fase 2 - Full Stack Python - Docker e entrega.md` — contêineres, CI/CD, SQL e projeto final web.
15. `14 - Fase 2 - Full Stack Java - Java e orientação a objetos.md` — JDK, IDE, sintaxe, fluxo, tipos, coleções, OOP, interfaces, herança e Git.
16. `15 - Fase 2 - Full Stack Java - Design e testes.md` — composição, padrões de projeto, IoC/DI, testes, TDD, genéricos, anotações, reflexão, lambdas e streams.
17. `16 - Fase 2 - Full Stack Java - Persistência.md` — entidades, repositórios, SQL, DDL/DML, índices, restrições, chaves, ORM/JPA, MongoDB e integração.
18. `17 - Fase 2 - Full Stack Java - Aplicações e sistemas.md` — Maven/Gradle, aplicações web, servidores, Spring Boot, microsserviços, algoritmos e desenho de sistemas.

As cinco imagens serão criadas em `4 - Full Notes/4.1 imagens/` e embutidas assim:

- `TI do zero ao Pro - Mapa das trilhas.svg` — `00 - Comece aqui.md`.
- `TI do zero ao Pro - Ciclo de dados.svg` — nota de Analista de Dados.
- `TI do zero ao Pro - Fluxo de aprendizado de máquina.svg` — nota de Cientista de Dados.
- `TI do zero ao Pro - Ciclo de desenvolvimento e QA.svg` — nota de Qualidade de Software.
- `TI do zero ao Pro - Comunicação cliente-servidor.svg` — nota de base web compartilhada.

## Fontes primárias por eixo

O desenho já registra a fonte oficial de cada eixo. Esta matriz orienta a leitura durante a autoria; cada nota deve conter apenas as referências que sustentam seus próprios módulos.

| Eixo | Fontes principais |
|---|---|
| Ordem e temas da grade | [EBAC — TI do zero ao Pro](https://ebaconline.com.br/it-start) |
| Lógica e Python | [Manual do Portugol Studio 2.0](https://diegopn.github.io/potoo-site/manual/portugol/) como referência comunitária da pseudolinguagem e [Tutorial Python](https://docs.python.org/3/tutorial/) |
| Web, HTML/CSS, HTTP e acessibilidade | [MDN Learn Web Development](https://developer.mozilla.org/en-US/docs/Learn_web_development) |
| JavaScript, React e Next.js | [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide), [React Learn](https://react.dev/learn), [Next.js App Router](https://nextjs.org/docs/app) |
| Git, repositórios e CI | [GitHub Docs](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github) e [GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions) |
| Dados, planilhas e BI | [Microsoft Excel](https://support.microsoft.com/en-us/excel/), [Google Sheets](https://support.google.com/docs/table/25273?hl=pt-BR), [Microsoft Learn Power BI](https://learn.microsoft.com/en-us/power-bi/), [Metabase](https://www.metabase.com/docs/latest/), [Qlik Sense](https://help.qlik.com/en-US/cloud-services/) |
| Estatística e modelagem | [NIST/SEMATECH e-Handbook](https://www.itl.nist.gov/div898/handbook/), [pandas](https://pandas.pydata.org/docs/user_guide/), [scikit-learn](https://scikit-learn.org/stable/getting_started.html), [XGBoost](https://xgboost.readthedocs.io/en/stable/) |
| SQL e bancos relacionais | [Tutorial PostgreSQL](https://www.postgresql.org/docs/current/tutorial.html) |
| Pipelines, automação e big data | [Apache Hop](https://hop.apache.org/manual/latest/getting-started/), [n8n Docs](https://docs.n8n.io/), [Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction), [PySpark](https://spark.apache.org/docs/latest/api/python/getting_started/index.html) |
| Django e APIs | [Django](https://docs.djangoproject.com/en/5.2/), [Django REST Framework](https://www.django-rest-framework.org/) |
| Java e persistência | [Dev.java](https://dev.java/learn/), [Spring Boot](https://docs.spring.io/spring-boot/tutorial/first-application/), [Maven](https://maven.apache.org/guides/getting-started/), [Gradle](https://docs.gradle.org/current/userguide/getting_started_eng.html), [Jakarta Persistence](https://jakarta.ee/specifications/persistence/), [MongoDB Manual](https://www.mongodb.com/docs/manual/) |
| QA, performance e segurança | [ISTQB CTFL](https://www.istqb.org/certifications/ctfl/), [Cypress](https://docs.cypress.io/app/core-concepts/testing-types), [Selenium](https://www.selenium.dev/documentation/webdriver/), [Appium Quickstart](https://appium.io/docs/en/latest/quickstart/), [JMeter](https://jmeter.apache.org/usermanual/get-started), [OWASP WSTG](https://wstg.owasp.org/stable/) |
| LGPD e trabalho ágil | [ANPD](https://www.gov.br/anpd/pt-br/acesso-a-informacao/perguntas-frequentes/perguntas-frequentes), [Lei 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm), [Scrum Guide](https://scrumguides.org/scrum-guide.html) |

## Matriz de cobertura da grade pública consultada

Esta matriz registra como os módulos da [página pública da EBAC](https://ebaconline.com.br/it-start), consultada em 09.12.2026, foram reorganizados nas notas autorais. A página pode mudar; os títulos das unidades são resumidos, sem reproduzir aulas ou materiais fechados.

| Parte da grade | Temas cobertos nesta versão | Notas |
|---|---|---|
| Fase 1 — pensamento computacional e lógica | Primeiros passos em TI, algoritmos, Portugol, variáveis, tipos, condicionais, repetições, funções, listas/dicionários e conversão Celsius/Fahrenheit | 01 |
| Fase 1 — exploração profissional | Dados, front-end, back-end, full stack e QA; HTTP, APIs, bancos relacionais/NoSQL, teste manual e Cypress em nível de descoberta | 02 |
| Analista de Dados | Fundamentos, métricas e KPIs, tipos e qualidade de dados, Python/ETL/ELT, extração via arquivos/APIs, estatística, visualização/Dash, planilhas avançadas/Excel/Sheets, macros/Solver, Power Query, Power BI/DAX/modelagem/storytelling, SQL, prática corporativa, LGPD, IA para BI, Qlik/Metabase, Pentaho/Hop, low-code/n8n, Azure/ADF/Data Lake/Synapse, Databricks/PySpark, Parquet/Delta | 03–04 |
| Cientista de Dados | Ciência de dados e ML, Python e Git, descoberta/storytelling/visualização, SQL e BI exploratório (Looker Studio/Data Studio e Power BI), análise exploratória e preparação, ausências/outliers/desbalanceamento, regressão linear/logística, Bayes, árvores/Random Forest, K-means, validação cruzada, regularização, PCA, ensembles, XGBoost, modelos de linguagem e projeto | 05–06 |
| Qualidade de Software | QA e competências, ciclo de desenvolvimento, princípios e pirâmide, caixa preta/branca, técnicas, risco, MVP, histórias/Gherkin, mobile/Appium/device farms e testes nativos, API/contrato, JavaScript/Cypress, Selenium e bindings, integração SQL/NoSQL, JMeter/BlazeMeter com prática local controlada de 50 usuários, Docker/CI/CD em duas ferramentas, métricas, segurança OWASP e projeto de e-commerce | 07–09 |
| Front-end compartilhado | Web, HTML/CSS/JavaScript/HTTP, Git/GitHub, responsividade, BEM/Sass/Bootstrap/Tailwind, NPM/Yarn, React/estado/estilos, Next.js/Redux, qualidade de código, cloud/DevOps, PWA, performance e micro frontends | 10 |
| Full Stack Python | Python básico e avançado, Linux, servidor e implantação, PostgreSQL/SQL/índices, async/geradores/algoritmos e consumo responsável de API, Django e comparação com Flask/ORM/admin/forms/views, WSGI/ASGI, HTTPX, REST/DRF, serialização/paginação/autenticação, Docker, CI/CD e projeto | 11–13 |
| Full Stack Java | JDK/IDE, APIs, sintaxe e orientação a objetos, collections/Git, design patterns/composição/DI, testes/TDD, genéricos/anotações/reflexão/lambdas/streams, entidades/repositórios, SQL/JPA/ORM/MongoDB, Maven/Gradle, servidor/Spring Boot, monólito/microsserviços, busca binária resolvida, algoritmos avançados e estudo resolvido de desenho de sistemas | 14–17 |

As notas 11–13 e 14–17 usam a base web compartilhada da nota 10; isso mantém o pré-requisito comum da experiência Front-end sem duplicar o mesmo material nas duas rotas.

## Tarefas

### Task 1: Mapa de navegação e preparação do curso

**Arquivos:**
- Criar: `4 - Full Notes/TI do zero ao Pro/00 - Comece aqui.md`

**Consome:** especificação de desenho e a grade pública descrita acima.

**Produz:** nota inicial que aponta para a Fase 1, apresenta as cinco alternativas e define como acompanhar atividades e projetos.

- [x] Escrever o propósito do curso, pré-requisitos, sequência e rotina recomendada.
- [x] Explicar a escolha de uma especialização depois da Fase 1; apresentar as cinco carreiras com o que a pessoa fará em cada uma.
- [x] Adicionar links para todos os 17 arquivos de conteúdo listados no plano.
- [x] Criar o diagrama `TI do zero ao Pro - Mapa das trilhas.svg` e embuti-lo na nota inicial.
- [x] Conferir que o mapa preserva a sequência base comum → escolha → especialização → projeto.

**Entrega:** nota inicial completa e navegável; links para notas futuras podem permanecer pendentes até a tarefa 7.

### Task 2: Fase 1 — lógica e exploração profissional

**Arquivos:**
- Criar: `01 - Fase 1 - Pensamento computacional e lógica.md`
- Criar: `02 - Fase 1 - Exploração das áreas de TI.md`

**Consome:** mapa de navegação.

**Produz:** base sem pré-requisitos técnicos e atividades de experimentação antes da escolha.

- [x] Ensinar decomposição, algoritmos, variáveis, tipos, condicionais, repetição, funções e coleções com exemplos progressivos em Portugol.
- [x] Explicar como transferir raciocínio para Python e Java; incluir solução comentada de conversão Celsius/Fahrenheit.
- [x] Apresentar Dados, front-end, back-end, full stack e QA com um exemplo de trabalho e uma atividade curta por área.
- [x] Incluir miniavaliação de preferência que apoie a escolha sem alegar que prevê adequação profissional.
- [x] Conferir que cada parte introdutória pública da Fase 1 aparece em uma seção ou atividade.

**Entrega:** duas notas de base completas, com exercícios corrigidos e fontes.

### Task 3: Trilhas de Analista e Cientista de Dados

**Arquivos:**
- Criar: `03 - Fase 2 - Analista de Dados - Base e ferramentas.md`
- Criar: `04 - Fase 2 - Analista de Dados - BI e entrega.md`
- Criar: `05 - Fase 2 - Cientista de Dados - Fundamentos e preparação.md`
- Criar: `06 - Fase 2 - Cientista de Dados - Modelos e projeto.md`

**Consome:** Fase 1 e matriz de fontes de dados, estatística, BI e ML.

**Produz:** duas trilhas de dados distintas, uma orientada a análise e decisão e outra a modelagem preditiva.

- [x] Na trilha de Analista, cobrir fundamentos de dados, métricas, Python/ETL/Git, estatística, planilhas, Power Query, DAX, visualização, SQL, prática corporativa, LGPD, IA em BI, Metabase/Qlik e infraestrutura de dados.
- [x] Na trilha de Cientista, cobrir descoberta, Python, SQL/BI exploratório, EDA, tratamento, desbalanceamento, estatística/probabilidade, modelos supervisionados, clustering, validação cruzada, regularização, PCA, ensembles, XGBoost e introdução crítica a modelos de linguagem, incluindo um exemplo de classificação com código e avaliação comentada.
- [x] Criar projeto autoral em cada trilha, com dados abertos ou fictícios, critérios de avaliação e seção de limitações.
- [x] Criar e embutir os diagramas de ciclo de dados e fluxo de aprendizado de máquina nas notas correspondentes.
- [x] Conferir cada uma das partes e atividades públicas das duas especializações contra a nota correspondente.

**Entrega:** quatro notas com explicações, exemplos, exercícios comentados, projetos e referências oficiais.

### Task 4: Trilha de Qualidade de Software

**Arquivos:**
- Criar: `07 - Fase 2 - Qualidade de Software - Fundamentos e estratégia.md`
- Criar: `08 - Fase 2 - Qualidade de Software - Automação e integrações.md`
- Criar: `09 - Fase 2 - Qualidade de Software - DevOps e projeto.md`

**Consome:** Fase 1 e fontes de testes, automação, performance, CI e segurança.

**Produz:** percurso da estratégia de teste até execução, relatório e portfólio.

- [x] Ensinar qualidade/QA, ciclo de desenvolvimento, níveis e tipos de teste, técnicas, risco, critérios de aceitação, user stories, Gherkin e teste exploratório.
- [x] Cobrir testes de API/contrato, automação Cypress e Selenium, mobile/Appium e testes nativos, integração SQL/NoSQL e performance com JMeter, incluindo carga local controlada de 50 usuários.
- [x] Explicar Docker, CI/CD com comparação de duas ferramentas, métricas, relatórios e projeto de e-commerce.
- [x] Limitar a parte de segurança a laboratório de demonstração autorizado, com referência a OWASP e descrição de correções defensivas.
- [x] Conferir todos os módulos iniciais e avançados e incluir exercícios corrigidos.
- [x] Criar e embutir o diagrama de ciclo de desenvolvimento e QA na nota de fundamentos.

**Entrega:** três notas com plano de teste e projeto final próprios.

### Task 5: Base web compartilhada e trilha Full Stack Python

**Arquivos:**
- Criar: `10 - Fase 2 - Base web compartilhada.md`
- Criar: `11 - Fase 2 - Full Stack Python - Python e ambiente.md`
- Criar: `12 - Fase 2 - Full Stack Python - Django e APIs.md`
- Criar: `13 - Fase 2 - Full Stack Python - Docker e entrega.md`

**Consome:** Fase 1 e documentação oficial de desenvolvimento web, Python, Django e operações.

**Produz:** fundamentos front-end reutilizados pelas rotas Python e Java, seguidos pelo back-end Python.

- [x] Na base web, abordar HTTP, HTML/CSS/JavaScript, Git/GitHub, responsividade, BEM, Sass, Bootstrap, Tailwind, React, Next.js, Redux, lint/testes, cloud, DevOps, PWA, performance e micro frontends.
- [x] Ensinar Python básico, Linux, PostgreSQL, SQL/índices, algoritmos, Git, async, geradores e testes.
- [x] Cobrir Django e comparação com Flask, ORM, administração, formulários/views, WSGI, APIs REST, autenticação, Docker e CI/CD.
- [x] Fazer projeto Full Stack com documentação de instalação, decisões, testes e limites.
- [x] Criar e embutir o diagrama de comunicação cliente-servidor na nota de base web.
- [x] Registrar links e versões das ferramentas consultadas e conferir todos os tópicos públicos da rota Python.

**Entrega:** quatro notas, com nota web marcada como compartilhada e ligada às duas rotas full stack.

### Task 6: Trilha Full Stack Java

**Arquivos:**
- Criar: `14 - Fase 2 - Full Stack Java - Java e orientação a objetos.md`
- Criar: `15 - Fase 2 - Full Stack Java - Design e testes.md`
- Criar: `16 - Fase 2 - Full Stack Java - Persistência.md`
- Criar: `17 - Fase 2 - Full Stack Java - Aplicações e sistemas.md`

**Consome:** base web compartilhada e documentação oficial Java, Spring e bancos de dados.

**Produz:** percurso Java do primeiro programa a uma aplicação web com persistência e desenho de sistemas.

- [x] Ensinar JDK/IDE, sintaxe, tipos, fluxo, coleções, OOP, interfaces, herança e Git.
- [x] Cobrir composição, padrões de projeto, IoC/DI, testes, TDD, genéricos, anotações, reflexão, lambdas e streams.
- [x] Cobrir entidades, repositórios, SQL, DDL/DML, índices, restrições, chaves, ORM/JPA, MongoDB e testes de integração.
- [x] Cobrir Maven/Gradle, servidores, Spring Boot, microsserviços, um algoritmo resolvido e um estudo de arquitetura com trade-offs, mantendo tópicos avançados sinalizados.
- [x] Construir um projeto de API de vendas com rubrica e conferir todos os tópicos públicos de Java.

**Entrega:** quatro notas com projeto demonstrável e fontes atuais.

### Task 7: Índices, ligações e revisão editorial

**Arquivos:**
- Modificar: `3 - Indexes/Estudo.md`
- Modificar: `3 - Indexes/Programação.md`
- Revisar: todos os arquivos em `4 - Full Notes/TI do zero ao Pro/`

**Consome:** as notas criadas nas tarefas 1–6.

**Produz:** curso navegável pelo Obsidian e revisão final da cobertura.

- [x] Adicionar todas as 18 notas aos dois índices, em ordem alfabética e sem duplicatas.
- [x] Conferir em cada nota cabeçalho `data`, `horário`, tags, divisória e título, sem variáveis de template sobrando.
- [x] Abrir o mapa e seguir cada link interno para verificar que resolve e que a nota de base web é compartilhada corretamente.
- [x] Comparar as cinco trilhas com a grade pública; registrar em cada nota de conteúdo fontes relacionadas e atividades com respostas.
- [x] Conferir os cinco SVGs na pasta `4 - Full Notes/4.1 imagens/` e os embeds nas notas iniciais, Dados, Ciência de Dados, QA e base web.
- [x] Rever vocabulário e exemplos em PT-BR; procurar afirmações desatualizadas, plágio acidental, exposição de dados pessoais ou instruções de segurança fora de laboratório.

**Entrega:** curso completo indexado, com todos os caminhos e cobertura editorial conferidos.

## Estado da entrega

- Execução concluída: 18 notas, cinco diagramas SVG e atualização dos dois índices.
- A revisão independente recomendou exemplos resolvidos mais profundos para modelos de dados e desenho de sistemas; foram acrescentados um fluxo de classificação reproduzível e código/estudo de arquitetura Java.
- Auditoria editorial confirmou cabeçalhos, tags, links, embeds, ordem alfabética dos índices e estrutura XML dos cinco SVGs.
- Não foram adicionados nem executados testes de software, pois a entrega é conteúdo de estudo, não uma implementação de aplicação.

## Verificação final

- A Fase 1 tem duas notas e prepara a escolha de uma especialização.
- As cinco especializações aparecem no mapa inicial e têm conteúdo, práticas e projeto.
- Cada módulo da grade pública foi mapeado para uma seção das notas.
- Toda nota final está linkada em `Estudo` e `Programação` em ordem alfabética.
- Não há arquivos temporários novos fora da pasta de planejamento; o diretório de curso contém apenas notas destinadas ao usuário.
