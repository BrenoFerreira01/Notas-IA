
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Qualidade de Software: DevOps e projeto

## Resultado de aprendizagem

Ligar feedback de qualidade ao fluxo de entrega, testar contêineres e pipelines, avaliar controles de segurança e organizar evidências úteis para uma decisão de liberação.

## 1. QA em DevOps

DevOps aproxima desenvolvimento e operações por colaboração, automação e feedback. CI integra mudanças frequentemente e executa verificações; entrega contínua mantém a solução pronta para publicar; implantação contínua automatiza a publicação segundo controles definidos. Um pipeline confiável começa com etapas rápidas e determinísticas e publica logs que não expõem segredos.

Docker empacota aplicação e dependências em imagens; contêineres são instâncias executadas a partir delas. Teste a imagem que será entregue: configuração, portas, usuário não privilegiado, saúde e dependências. Em CI, valide compilação, testes unitários, contrato, integração e artefato. GitHub Actions, Jenkins, GitLab CI e Azure Pipelines são opções; comandos e nomes variam entre provedores.

Métricas ajudam a identificar tendência, não a premiar volume sem contexto. Registre tempo de feedback, falhas escapadas, taxa de retrabalho, estabilidade e cobertura por risco. Cobertura de linhas não diz se a regra de negócio foi validada.

## 2. Segurança para quem testa

Verificação de segurança deve ocorrer em aplicação própria ou laboratório criado para isso, com autorização e escopo explícitos. O OWASP Web Security Testing Guide organiza áreas como configuração, autenticação, autorização e validação de entrada. Use um ambiente isolado e dados fictícios.

Defesas a verificar incluem consultas parametrizadas contra injeção, validação no servidor, autorização para cada recurso, cookies protegidos, gestão de sessão, limites de tentativas, mensagens de erro sem dados internos e menor privilégio. Em NoSQL, operadores e filtros também precisam de validação. Relate vulnerabilidade com reprodução mínima, impacto e correção; não explore serviços reais sem autorização.

## 3. Projeto final — loja fictícia

Planeje, execute e relate testes para um fluxo de catálogo, carrinho e pedido.

### Escopo

- Histórias e critérios de aceitação para busca, carrinho, checkout e acompanhamento.
- Mapa de riscos e plano de teste com níveis, ambientes, massa de dados e critérios de saída.
- Verificações de interface, API e banco; um teste mobile ou justificativa para deixá-lo fora.
- Testes de desempenho em ambiente local controlado, com carga documentada.
- Pipeline de CI que execute checagens reproduzíveis e guarde relatórios sem tokens.
- Repita a mesma etapa de CI em duas plataformas (por exemplo, GitHub Actions e Jenkins ou Azure Pipelines) e compare permissões, configuração, relatórios e manutenção.
- Revisão de controles de autenticação, autorização e entrada no próprio ambiente.

### Entregáveis

1. README com como executar e escopo autorizado.
2. Histórias, critérios, riscos e plano.
3. Evidência de casos automatizados e exploratórios.
4. Relatório de defeitos e resultados de desempenho.
5. Decisão de liberação: pronto, bloqueado ou pronto com risco aceito por responsável.
6. Reflexão sobre cobertura que faltou e próximo experimento.

### Exercício e gabarito

Uma suíte de regressão passou, mas o pipeline usou um banco vazio e pulou permissões. A versão está pronta?

**Gabarito:** não há evidência suficiente. O relatório deve explicitar ambiente e lacunas. Acrescente fixture controlada e casos para usuário autorizado e não autorizado; execute a suíte na configuração de integração prevista. Aprovação de risco é decisão do responsável pelo produto, não do teste automatizado.

## Carreira e portfólio

Mantenha no portfólio um exemplo de plano, um relatório claro e um teste automatizado com contexto. Explique sua contribuição e o que aprendeu; não divulgue código ou evidências de projetos de terceiros. Como próximo passo, escolha um tópico para aprofundar: automação web/API, teste mobile, desempenho ou segurança defensiva.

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
