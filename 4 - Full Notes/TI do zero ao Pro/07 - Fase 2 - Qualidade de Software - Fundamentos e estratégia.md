
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Qualidade de Software: fundamentos e estratégia

## Resultado de aprendizagem

Levantar riscos, escrever critérios de aceitação observáveis, planejar testes e comunicar evidências de modo que a equipe possa decidir o que corrigir e o que liberar.

![[TI do zero ao Pro - Ciclo de desenvolvimento e QA.svg]]

## 1. O que QA faz

Qualidade é responsabilidade compartilhada. QA (Quality Assurance) ajuda a melhorar processos e prevenir defeitos; testes executados ajudam a encontrar falhas no produto e reduzir incerteza. Testar não prova ausência de defeitos: um resultado válido descreve o ambiente, a versão, os dados e o que foi observado.

Um defeito é uma condição no artefato; uma falha é um comportamento incorreto observado; um erro humano pode introduzir o defeito. Diferencie também severidade (impacto) de prioridade (ordem de correção). Um defeito visual pode ser muito prioritário se impedir uma tarefa essencial.

## 2. Testes no ciclo de desenvolvimento

Teste pode ocorrer antes e depois de integrar código: refinamento de requisitos, revisão, teste unitário, teste de componente, integração, sistema e aceite. Manutenção e mudanças exigem regressão. Shift left significa incluir qualidade mais cedo, sem remover a necessidade de testar o produto integrado.

Os sete princípios associados ao CTFL incluem: testar revela presença de defeitos, não prova ausência; teste exaustivo é impraticável; testar cedo economiza retrabalho; defeitos tendem a se concentrar; repetir sempre os mesmos testes perde eficácia; abordagem depende do contexto; e ausência de defeitos encontrados não garante produto útil.

A pirâmide de testes é uma heurística: muitos testes rápidos e localizados, uma quantidade menor de integração e menos testes de interface custosos. A proporção depende do produto. Teste de caixa-preta verifica entradas e saídas sem depender da implementação; caixa-branca usa conhecimento estrutural; abordagens baseadas em experiência dependem de investigação informada.

Técnicas úteis: classes de equivalência, valores-limite, tabela de decisão, transição de estado, cobertura de decisões e teste exploratório com notas de sessão. Planeje por risco: impacto × probabilidade × dificuldade de detectar. Registre o que ficou fora.

## 3. Critérios, histórias e Gherkin

Uma história descreve necessidade e valor, não uma lista de telas. Critérios de aceitação esclarecem comportamentos testáveis. A definição de pronto é um acordo da equipe, não prova matemática de qualidade.

Um MVP (produto mínimo viável) é a menor entrega que permite testar uma hipótese de valor com aprendizado real. Não significa ignorar qualidade, privacidade ou risco: defina escopo pequeno, critérios observáveis e o que fará a equipe continuar, revisar ou interromper a experiência.

Exemplo de história: “Como cliente, quero acompanhar um pedido para saber se ele foi enviado”.

    Cenário: pedido enviado
      Dado que o pedido confirmado tem código de rastreio
      Quando a pessoa abre o acompanhamento
      Então deve ver o status e a data da última atualização

Inclua cenários para pedido inexistente, atraso na atualização e usuário sem permissão. Gherkin ajuda a conversar; não substitui detalhes técnicos ou revisão humana.

## 4. Planejamento e relatório

Um plano conciso registra objetivo, escopo, riscos, ambiente, dados, tipos de teste, critérios de entrada/saída, responsáveis e evidências. Um relatório de defeito útil contém versão, passos mínimos para reproduzir, resultado esperado, resultado observado, evidência sem dados pessoais e impacto. Teste exploratório combina aprendizado e execução; anote o que foi investigado para permitir continuidade.

Em times ágeis, qualidade participa do refinamento, planejamento, daily, revisão e retrospectiva conforme a forma de trabalho. Scrum e Kanban são formas de organizar colaboração; nenhum ritual garante qualidade por si só. GitHub pode guardar testes e documentação, com revisão de alterações.

## Prática guiada

Para um formulário de cadastro, teste a regra “a senha deve ter pelo menos 12 caracteres e confirmação igual”.

### Resposta comentada

Casos: 11 caracteres (rejeitar), 12 (aceitar se todos os demais critérios forem válidos), confirmação diferente (rejeitar), campos vazios (rejeitar), espaços finais conforme regra explícita. A senha não deve aparecer em logs ou capturas. Registre quais regras adicionais — por exemplo, senha vazada, MFA e limite de tentativas — pertencem a outra decisão de segurança.

## Plano de desenvolvimento profissional

Escolha uma habilidade por vez: escrever critérios claros, automatizar um fluxo, analisar logs ou comunicar risco. Faça uma pequena prática, peça revisão a alguém e registre o que mudou. Um currículo deve distinguir estudo, experiência profissional e projeto pessoal; não apresente atividade fictícia como trabalho real.

## Fontes

- [EBAC — Qualidade de Software e grade de QA](https://ebaconline.com.br/it-start)
- [ISTQB — Certified Tester Foundation Level v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/)
- [Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [GitHub Docs — repositórios](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## Próxima etapa

Automatize partes repetíveis da estratégia em [[08 - Fase 2 - Qualidade de Software - Automação e integrações]].
