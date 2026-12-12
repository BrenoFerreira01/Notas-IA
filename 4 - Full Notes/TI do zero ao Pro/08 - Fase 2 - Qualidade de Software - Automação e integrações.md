
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Qualidade de Software: automação e integrações

## Resultado de aprendizagem

Nesta nota, você vai selecionar automações que reduzam risco e retrabalho, validar APIs e integrações e interpretar testes de desempenho sem confundir ferramenta com estratégia.

## 1. Fundamentos de JavaScript para testes

Automação costuma preparar um estado, executar uma ação e conferir um resultado. Para entender os testes desta trilha, reconheça variáveis, funções, arrays, objetos, condições, repetições, módulos, promises e `async/await`.

Uma promise representa uma operação que terminará depois, como consultar um serviço. `async/await` permite escrever esse fluxo em uma ordem mais fácil de acompanhar. Em um teste, não basta iniciar a ação: espere uma condição observável, como uma resposta ou uma mensagem na tela.

TDD é um ciclo: escreva um teste pequeno, veja a regra falhar, altere o código e confirme que o teste passa. Ele orienta uma mudança; não substitui o entendimento do requisito.

## 2. Web e API

Escolha o nível de teste pela regra que você quer verificar:

- **Unidade:** uma função ou regra isolada, como validar quantidade positiva.
- **Componente ou integração:** partes conectadas, como serviço e banco de teste.
- **API:** contrato, validação, autenticação, autorização e comportamento observável.
- **Interface:** jornada real pelo navegador ou dispositivo.

Uma API REST define como programas conversam. `GET` consulta; `POST` geralmente cria; `PUT` substitui um recurso; `PATCH` faz uma alteração parcial; `DELETE` remove ou agenda remoção conforme o contrato. Idempotência descreve se repetir a operação mantém o mesmo efeito. Documente efeitos colaterais para que uma repetição não crie compras duplicadas.

Para cada chamada, confira método, código HTTP, esquema JSON, cabeçalhos, paginação e erros. OpenAPI descreve o contrato; Postman pode exercitar chamadas; testes automatizados permitem repetir as verificações. Em vez de conferir apenas se a resposta foi “200”, teste as regras que importam para o produto.

### Exemplo de contrato

Para `POST /pedidos`, organize quatro casos: corpo válido, produto inexistente, quantidade zero e ausência de autorização. Em cada um, confira código HTTP, campos da resposta e estado gravado. Depois repita uma requisição válida com o mesmo identificador e confirme se o sistema evita pedido duplicado, caso o contrato prometa essa proteção.

Se algo falhar, registre qual caso executou, qual resposta esperava e o que recebeu. Essa evidência ajuda a separar erro de validação, falha de autorização e problema de persistência.

## 3. Cypress e Selenium

Cypress oferece execução integrada ao navegador e ferramentas de diagnóstico. Selenium WebDriver automatiza navegadores por uma API padronizada, com ecossistema e bindings para várias linguagens. Escolha pela arquitetura, navegadores exigidos, experiência da equipe e integração com o restante do projeto.

Como exercício comparativo, execute o mesmo fluxo simples com Selenium em Java, Python ou JavaScript. Registre preparação, forma de esperar por elementos e evidências que a ferramenta oferece. Ruby e C# também aparecem no ecossistema; confirme suporte e compatibilidade antes de escolher.

Testes de interface ficam frágeis quando dependem de seletores visuais acidentais, pausas fixas e estado compartilhado. Prefira seletores estáveis definidos pela equipe, espere condições observáveis e isole dados. Reserve testes de ponta a ponta para jornadas importantes; não transforme cada detalhe de layout em uma execução completa no navegador.

## 4. Mobile e device farms

Uma jornada móvel depende de sistema, versão, resolução, orientação, rede e permissões. Appium automatiza apps e navegadores móveis. Uma device farm amplia a combinação de aparelhos, mas adiciona custo e diferenças de ambiente.

Comece com jornadas críticas em poucos dispositivos e amplie a cobertura conforme o risco. Registre logs sem dados pessoais. Em equipes nativas, testes Kotlin para Android e Swift para iOS verificam regras e componentes locais; eles complementam, mas não substituem, uma jornada automatizada com Appium.

## 5. Banco de dados e contrato de integração

Teste SQL com valores válidos e inválidos, filtros, `JOIN`, restrições e transações. Em NoSQL, confira a estrutura dos documentos, consultas e operadores usados pela aplicação. Use dados isolados por execução e limpe a massa de teste de forma previsível.

Verifique também o limite entre API e banco. Uma resposta não deve expor campos internos nem retornar dados de outra pessoa. Se o teste falha apenas depois de uma execução anterior, verifique se a massa de dados foi compartilhada sem controle.

## 6. Desempenho

Antes de iniciar um teste, defina o comportamento que quer medir:

- **Carga:** resposta sob o volume esperado.
- **Estresse:** ponto em que o sistema deixa de atender ao serviço.
- **Pico:** reação a um aumento súbito.
- **Endurance:** degradação durante uma execução prolongada.
- **Escalabilidade:** como a capacidade muda quando recursos são adicionados.

JMeter modela amostras e grupos de usuários. Registre ambiente, perfil de carga, dados, latência por percentil, taxa de erro e throughput. Uma quantidade isolada de requisições por segundo não explica a experiência da pessoa usuária.

Como exercício, use carga controlada de 50 usuários virtuais contra a aplicação local. Defina limites para interromper, registre as condições e trate 50 apenas como valor de prática, não como meta universal. Execute somente em sistema próprio ou com autorização explícita. BlazeMeter e serviços de nuvem podem executar ou analisar carga, mas não substituem cenário reproduzível, autorização, orçamento e limites.

## Exercício e resposta

Uma interface de checkout demora às vezes 8 segundos. Antes de automatizar carga, registre versão e ambiente, os passos e dados usados, usuários concorrentes, ritmo de chegada, duração, percentis de latência, erros, CPU, memória e configuração de rede.

Comece com um cenário pequeno e autorizado. Automatizar carga sem controle pode afetar outras pessoas e não revela a causa sozinho. Compare resultados entre execuções equivalentes e anote o que mudou no ambiente.

## Prática de portfólio

Para uma API local fictícia, documente um contrato, escreva cenários positivos e negativos e automatize um fluxo simples de leitura e criação. Acrescente uma verificação de interface no navegador. Explique quais casos não automatizou, por que escolheu essa camada e que evidência coletaria se algo falhasse.

## Fontes

- [EBAC — automação de QA, Cypress, Selenium, API, mobile e desempenho](https://ebaconline.com.br/it-start)
- [Cypress — tipos de teste](https://docs.cypress.io/app/core-concepts/testing-types)
- [Selenium WebDriver — documentação](https://www.selenium.dev/documentation/webdriver/)
- [Appium — quickstart](https://appium.io/docs/en/latest/quickstart/)
- [JMeter — primeiros passos](https://jmeter.apache.org/usermanual/get-started)
- [MDN — JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

## Próxima etapa

Integre verificações ao fluxo de entrega e conclua o projeto em [[09 - Fase 2 - Qualidade de Software - DevOps e projeto]].

---
