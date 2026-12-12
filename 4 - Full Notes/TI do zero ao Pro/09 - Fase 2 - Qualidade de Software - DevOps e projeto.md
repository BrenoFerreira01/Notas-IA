
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Qualidade de Software: DevOps e projeto

## Resultado de aprendizagem

Nesta etapa, você conecta feedback de qualidade ao fluxo de entrega, testa contêineres e pipelines, avalia controles de segurança e organiza evidências para uma decisão de liberação.

## 1. QA em DevOps

DevOps aproxima desenvolvimento e operações por meio de colaboração, automação e feedback. Integração contínua (CI) junta mudanças com frequência e executa verificações. Entrega contínua mantém a versão pronta para publicar; implantação contínua automatiza a publicação conforme controles definidos.

Um pipeline confiável começa com etapas rápidas e repetíveis. Por exemplo: validar formatação e dependências, executar testes unitários, verificar contrato e integração, então construir o artefato. Se uma etapa falha, publique logs úteis sem expor segredos.

Docker empacota a aplicação e suas dependências em imagens. Contêineres são instâncias executadas a partir dessas imagens. Teste a mesma imagem que será entregue: configuração, portas, usuário não privilegiado, estado de saúde e dependências.

GitHub Actions, Jenkins, GitLab CI e Azure Pipelines são alternativas. Compare permissões, configuração, relatórios e manutenção, além de onde os artefatos serão armazenados.

Métricas ajudam a perceber tendências, mas volume sozinho não mede qualidade. Acompanhe tempo de feedback, falhas que escaparam, retrabalho, estabilidade e cobertura de risco. Cobertura de linhas não prova que as regras de negócio foram verificadas.

## 2. Segurança para quem testa

Verifique segurança somente em aplicação própria ou laboratório criado para isso, com autorização e escopo explícitos. O OWASP Web Security Testing Guide organiza áreas como configuração, autenticação, autorização e validação de entrada. Use ambiente isolado e dados fictícios.

Entre as defesas a observar estão consultas parametrizadas contra injeção, validação no servidor, autorização para cada recurso, cookies protegidos, gestão de sessão, limites de tentativas, mensagens sem dados internos e princípio do menor privilégio. Em NoSQL, valide operadores e filtros também.

Um relato defensivo contém reprodução mínima, impacto e correção sugerida. Evite testar serviços reais sem autorização e não compartilhe evidências que revelem dados ou credenciais.

## 3. Projeto final — loja fictícia

Planeje, execute e relate testes para o catálogo, carrinho e fluxo de pedido. Use este roteiro para mostrar como uma decisão de QA se transforma em evidência:

### Escopo

- Escreva histórias e critérios de aceitação para busca, carrinho, checkout e acompanhamento.
- Faça um mapa de riscos e um plano com níveis de teste, ambientes, dados e critérios de saída.
- Verifique interface, API e banco; inclua um teste mobile ou justifique por que não o fez.
- Execute uma carga documentada em ambiente local controlado.
- Monte um pipeline de CI que faça verificações repetíveis e guarde relatórios sem tokens.
- Execute a mesma etapa de CI em duas plataformas, como GitHub Actions e Jenkins ou Azure Pipelines. Compare permissões, configuração, relatórios e manutenção.
- Revise autenticação, autorização e validação de entrada no ambiente próprio.

### Entregáveis

1. README com instruções para executar e escopo autorizado.
2. Histórias, critérios, riscos e plano de teste.
3. Evidências de casos automatizados e exploratórios.
4. Relatório de defeitos e resultados de desempenho.
5. Decisão de liberação: pronto, bloqueado ou pronto com risco aceito pela pessoa responsável.
6. Registro de cobertura que faltou e do próximo experimento.

Ao terminar, outra pessoa deve conseguir repetir ao menos uma verificação e entender por que a equipe tomou a decisão final.

### Exercício e gabarito

Uma suíte de regressão passou, mas o pipeline usou um banco vazio e pulou testes de permissão. A versão está pronta?

**Gabarito:** ainda não há evidência suficiente. O relatório precisa declarar o ambiente e as lacunas. Acrescente uma fixture controlada e casos de usuário autorizado e não autorizado; execute a suíte na configuração de integração prevista. A pessoa responsável pelo produto aceita ou rejeita riscos; um teste automatizado não toma essa decisão sozinho.

## Carreira e portfólio

Mantenha um exemplo de plano, um relatório claro e um teste automatizado acompanhado de contexto. Explique sua contribuição e o que aprendeu; não divulgue código ou evidências de projetos de terceiros.

Escolha um próximo tema para aprofundar: automação web/API, testes mobile, desempenho ou segurança defensiva. Um artefato bem explicado mostra seu raciocínio com mais clareza do que uma lista de ferramentas.

## Fontes

- [EBAC — QA avançado, DevOps, Docker, métricas, segurança e projeto](https://ebaconline.com.br/it-start)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/stable/)
- [Docker — documentação](https://docs.docker.com/)
- [GitHub Actions — entender workflows](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [ISTQB CTFL v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/)
- [ANPD — perguntas frequentes](https://www.gov.br/anpd/pt-br/acesso-a-informacao/perguntas-frequentes/perguntas-frequentes)
- [Lei nº 13.709/2018 — LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm)

## Navegação

- [[07 - Fase 2 - Qualidade de Software - Fundamentos e estratégia]]
- [[08 - Fase 2 - Qualidade de Software - Automação e integrações]]
- [[00 - Comece aqui]]

---
