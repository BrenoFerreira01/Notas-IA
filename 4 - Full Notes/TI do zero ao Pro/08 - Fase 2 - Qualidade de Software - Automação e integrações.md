
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Qualidade de Software: automação e integrações

## Resultado de aprendizagem

Selecionar automação que reduza risco e retrabalho, validar APIs e integrações, e interpretar testes de desempenho sem confundir ferramenta com estratégia.

## 1. Fundamentos de JavaScript para testes

Para ler automação, reconheça variáveis, funções, arrays, objetos, condição, repetição, módulos, promises e async/await. Em testes, mantenha a intenção clara: preparar estado, executar ação e conferir resultado. TDD é um ciclo em que um teste pequeno orienta a mudança de código; não substitui entendimento do requisito.

## 2. Web e API

Teste a camada adequada:

- **Unidade:** função ou regra isolada.
- **Componente/integração:** partes conectadas, como serviço e banco de teste.
- **API:** contrato, validação, autenticação, autorização e comportamento observável.
- **Interface:** jornada real pelo navegador ou dispositivo.

Para uma API REST, valide métodos, códigos de resposta, esquema JSON, cabeçalhos, paginação e erros. GET consulta; POST geralmente cria; PUT substitui um recurso; PATCH aplica alterações parciais; DELETE remove ou agenda remoção conforme o contrato. Idempotência e efeitos colaterais devem estar documentados. Swagger/OpenAPI descreve o contrato; Postman pode exercitar chamadas; automação deve garantir que as mesmas verificações possam ser repetidas.

### Exemplo de contrato

Para POST /pedidos, verifique corpo válido, produto inexistente, quantidade zero, ausência de autorização e repetição da requisição. Confirme código HTTP, campos de resposta, gravação esperada e que uma falha não deixe estado parcial. Em vez de testar apenas respostas “200”, confira regras de negócio.

## 3. Cypress e Selenium

Cypress oferece execução integrada ao navegador e ferramentas de diagnóstico; Selenium WebDriver automatiza navegadores por uma API padronizada, com ecossistema e bindings para linguagens diferentes. Escolha pela arquitetura, navegadores, experiência da equipe e necessidade de integração.

Como exercício comparativo, execute um mesmo fluxo simples com o binding Selenium de Java, Python ou JavaScript e descreva setup, esperas e evidências. Ruby e C# também aparecem no ecossistema; confirme suporte e compatibilidade da versão antes de escolher.

Testes de interface ficam frágeis quando dependem de seletores visuais acidentais, esperas fixas e estado compartilhado. Prefira seletores estáveis definidos pela equipe, espere condições observáveis e isole dados. Não transforme cada detalhe de layout em teste de ponta a ponta.

## 4. Mobile e device farms

Planeje testes por sistema, versão, resolução, orientação, rede e permissões. Appium permite automatizar apps e navegadores móveis; uma device farm amplia combinações de aparelho, mas traz custo e diferenças de ambiente. Comece com jornadas críticas em poucos dispositivos e adicione cobertura conforme risco. Registre logs sem dados pessoais.

Em equipes nativas, testes unitários também podem usar ferramentas do ecossistema Kotlin para Android e Swift para iOS. Esses testes verificam regras e componentes locais; não substituem automação de jornada com Appium.

## 5. Banco de dados e contrato de integração

Teste SQL com valores válidos e inválidos, filtros, JOIN, restrições e transações. Em NoSQL, teste estrutura do documento, consultas e operadores usados pela aplicação. Use dados isolados por execução; limpe a massa de teste de forma previsível. Verifique que a API não retorna campos internos ou dados de outro usuário.

## 6. Desempenho

- **Carga:** comportamento sob volume esperado.
- **Estresse:** ponto em que o sistema deixa de atender ao serviço.
- **Pico:** resposta a aumentos súbitos.
- **Endurance:** degradação em execução prolongada.
- **Escalabilidade:** como a capacidade muda ao adicionar recursos.

JMeter modela amostras e grupos de usuários. Registre ambiente, perfil de carga, dados, latência por percentil, taxa de erro e throughput. Um número isolado de requisições por segundo não explica a experiência. Execute somente em sistema próprio ou com autorização explícita; não teste serviços públicos de terceiros. No projeto, use como exercício uma carga controlada de 50 usuários virtuais contra a aplicação local, registre limites de parada e não trate essa quantidade como meta de desempenho universal.

BlazeMeter e serviços de nuvem são opções gerenciadas para executar ou analisar carga; o serviço não elimina a necessidade de cenário reproduzível, autorização, orçamento e limites de execução.

## Exercício e resposta

Uma interface de checkout demora às vezes 8 segundos. O que registrar antes de automatizar uma carga?

**Resposta:** definir versão e ambiente, passos e dados, número de usuários concorrentes, ritmo de chegada, duração, percentis de latência, erros, CPU/memória e configuração da rede. Reproduzir primeiro um cenário pequeno e autorizado. Automatizar carga sem controle pode afetar outros usuários e não revela causa sozinho.

## Prática de portfólio

Para uma API local fictícia, documente um contrato, escreva cenários positivos e negativos e automatize um fluxo simples de leitura e criação. Acrescente uma verificação de interface no navegador e explique quais casos não automatizou e por quê.

## Fontes

- [EBAC — automação de QA, Cypress, Selenium, API, mobile e desempenho](https://ebaconline.com.br/it-start)
- [Cypress — tipos de teste](https://docs.cypress.io/app/core-concepts/testing-types)
- [Selenium WebDriver — documentação](https://www.selenium.dev/documentation/webdriver/)
- [Appium — quickstart](https://appium.io/docs/en/latest/quickstart/)
- [JMeter — primeiros passos](https://jmeter.apache.org/usermanual/get-started)
- [MDN — JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

## Próxima etapa

Integre os testes ao fluxo de entrega e conclua o projeto em [[09 - Fase 2 - Qualidade de Software - DevOps e projeto]].
