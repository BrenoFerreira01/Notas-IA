
data: 08.12.2026
horário: 15:51
Tags: [[Estudo]], [[Programação]], [[Carreira]]

---

# Roadmap para uma boa vaga de desenvolvedor web

## Direção recomendada

O recorte de vagas e perfis deste vault aponta uma rota prática: **frontend como foco principal, com React e TypeScript, e fundamentos suficientes de backend para integrar serviços**. HTML, CSS, JavaScript, APIs e Git aparecem antes de diferenciais como Docker, nuvem ou ferramentas de estado.

Essa escolha concentra o estudo em uma stack reconhecível nas vagas pesquisadas. Se uma empresa que você quer atingir usa Angular, Vue ou outra stack, adapte a etapa de framework; mantenha os fundamentos.

Pesquisas que embasaram este roteiro:

- [[Pesquisa - perfis de desenvolvedores web em grandes empresas no LinkedIn]]
- [[Pesquisa - requisitos mais recorrentes em vagas júnior de desenvolvimento web]]

## Etapa 1 — Fundamentos da web

Aprenda como navegador e servidor se comunicam: URL, DNS em nível conceitual, HTTP, requisição/resposta, HTML, CSS, JavaScript e ferramentas do navegador.

- HTML semântico, links, imagens, listas e formulários.
- CSS: cascata, especificidade, box model, Flexbox, Grid, responsividade e estados de foco.
- Acessibilidade inicial: estrutura de títulos, labels, contraste, teclado e texto alternativo.
- Git/GitHub: commits pequenos, branches, push e README.

**Projeto de saída:** site responsivo de várias páginas ou uma landing page a partir de um protótipo. Precisa funcionar em celular e desktop, permitir navegação por teclado e estar publicado.

**Pronto para avançar quando:** você consegue montar uma página sem copiar um tutorial inteiro e explicar a estrutura e os estilos.

## Etapa 2 — JavaScript para construir interfaces

Consolide JavaScript antes de tentar resolver tudo com um framework.

- Tipos, variáveis, funções, escopo e módulos.
- Arrays e objetos, métodos comuns, imutabilidade básica e manipulação de dados.
- DOM, eventos, formulários e validação.
- Promises, async/await, fetch, JSON e tratamento de erros.
- Depuração com console e DevTools; leitura de mensagens de erro.

**Projeto de saída:** página que consulta uma API pública, permite busca/filtro e apresenta estados de carregamento, erro e resultado vazio.

**Pronto para avançar quando:** você consegue rastrear dados desde a interação do usuário até a atualização da tela e corrigir erros comuns sem depender de copiar uma solução pronta.

## Etapa 3 — React e TypeScript

Estude React com JavaScript já confortável e acrescente TypeScript aos poucos.

- Componentes, props, composição, listas e chaves.
- Estado, eventos, hooks básicos e efeitos quando necessários.
- Formulários, validação, carregamento de dados e divisão em componentes.
- TypeScript: tipos de dados, objetos, unions, funções, props e respostas de API.
- Roteamento e organização de pastas; escolha uma biblioteca de cada vez.
- Testes de componentes e comportamento essencial.

**Projeto de saída:** aplicação de tarefas ou catálogo com rotas, filtros, formulários, persistência de dados/API e testes de fluxos principais. Use design responsivo e acessível.

**Pronto para avançar quando:** consegue explicar por que um componente atualiza, como os dados fluem e como representa tipos e erros da API.

## Etapa 4 — Entrega com qualidade

Use boas práticas enquanto constrói os projetos, não só no final.

- Fluxo de trabalho com branches, pull requests e commits que descrevem mudanças.
- Componentização e separação entre interface, chamadas de API e regras do domínio.
- Estados de carregamento, erro, vazio e sucesso.
- Acessibilidade básica e navegação por teclado.
- Testes automatizados para regras e fluxos importantes.
- Performance básica: imagens adequadas, evitar trabalho desnecessário e medir antes de otimizar.
- README claro, decisões técnicas, instruções para executar e link de demonstração.

**Projeto de saída:** revise e melhore um projeto anterior como se outra pessoa fosse mantê-lo. Peça feedback, registre problemas encontrados e mostre o que mudou.

## Etapa 5 — Backend e banco de dados básicos

Faça esta etapa para abrir caminho a vagas full-stack ou para entender melhor integrações frontend.

- Node.js e uma opção de servidor, como Express ou NestJS.
- Rotas REST, métodos HTTP, status codes, JSON e validação de entrada.
- CRUD e noções de autenticação e segurança de dados.
- SQL: SELECT, JOIN, INSERT, UPDATE, tabelas, chaves e relações.
- PostgreSQL ou MySQL; escolha um banco relacional antes de estudar NoSQL.
- Variáveis de ambiente e segredos fora do repositório.

**Projeto de saída:** sistema web de ponta a ponta com cadastro, operações CRUD, banco relacional, validação e deploy. Um Kanban ou sistema de gestão financeira já aparece na nota [[Projetos para enriquecer meu portfólio de programação]]; escolha somente um e limite o escopo inicial.

## Etapa 6 — Portfólio e candidatura

Monte **dois ou três projetos concluídos e bem explicados**, não uma coleção de tutoriais pela metade.

- Publique a aplicação e mantenha o repositório acessível.
- Descreva o problema, decisões, stack, instalação, testes e limitações.
- Inclua capturas de tela e link da demonstração.
- Mostre seu papel em cada projeto e o que você aprendeu.
- Organize LinkedIn e currículo para destacar projetos, prática, colaboração e resultados verificáveis.
- Leia requisitos da vaga e ajuste a candidatura sem inventar experiência.

### Preparação para entrevistas

- Treine JavaScript, arrays/objetos, funções, eventos, promises e depuração.
- Revise HTML/CSS responsivos, React, TypeScript, REST, Git e SQL básico.
- Pratique exercícios curtos de lógica e estruturas de dados; use [[Notação Big O]] como apoio.
- Prepare uma apresentação de cada projeto: problema, arquitetura, decisão difícil, bug resolvido e melhoria futura.
- Leia documentação técnica em inglês e pratique explicar decisões de forma simples.

Candidate-se a estágio e vagas júnior quando conseguir terminar os projetos e conversar sobre eles. Você não precisa dominar cada diferencial anunciado para enviar uma candidatura.

## Diferenciais: estudar na ordem certa

Depois da base e de pelo menos um projeto completo, escolha diferenciais conforme as vagas que você quer:

1. Next.js se as vagas alvo pedirem aplicações React com renderização e roteamento do framework.
2. Tailwind ou uma biblioteca de componentes se aparecer na stack da equipe.
3. Docker e CI/CD para entender o caminho do código até produção.
4. Nuvem, GraphQL, WebSockets ou NoSQL somente quando houver projeto ou vaga que justifique.

Não acumule ferramentas no currículo sem um projeto que demonstre como você as usou.

## Como avaliar uma “boa vaga”

Além do nome da empresa ou salário, procure entender:

- O que se espera de alguém júnior e quais tarefas terá nos primeiros meses.
- Se há onboarding, mentoria, revisão de código e apoio de pessoas mais experientes.
- Como o time trabalha com design, produto, QA e backend.
- Qual é o regime de contratação, remuneração total, jornada e modalidade.
- Se a vaga oferece um caminho de aprendizagem e responsabilidades compatíveis.

Vagas com listas extensas de ferramentas podem misturar requisitos e diferenciais. Use a conversa com recrutamento para descobrir o que é realmente necessário no dia a dia.

## Materiais de estudo

- [MDN — Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development/): trilha de fundamentos frontend, incluindo HTML, CSS e JavaScript.
- [React — Learn](https://react.dev/learn): tutorial e conceitos oficiais do React.
- [TypeScript — Handbook](https://www.typescriptlang.org/docs/handbook/intro.html): guia oficial; comece depois de JavaScript.
- [Git — documentação e livro](https://git-scm.com/book/en/v2): conceitos e uso de Git.
- [[Next.js - como usar o básico]] e [[Next.js - como criar o frontend de um projeto]]: materiais existentes neste vault; use após aprender React.

## Checklist de progresso

- [ ] Fiz e publiquei um site responsivo com HTML e CSS semânticos.
- [ ] Criei uma interface JavaScript que consome API e trata estados de erro e carregamento.
- [ ] Sei usar Git com branches, commits e pull requests.
- [ ] Entreguei uma aplicação React com TypeScript e testes básicos.
- [ ] Publiquei dois ou três projetos com README e demonstração.
- [ ] Consigo explicar meu código, decisões, bugs e próximos passos.
- [ ] Adaptei currículo e LinkedIn às vagas que realmente quero.

**Ritmo:** siga por entregáveis, não por um prazo fixo. Se estudar pouco tempo por semana, mantenha a sequência e reduza o escopo dos projetos.
