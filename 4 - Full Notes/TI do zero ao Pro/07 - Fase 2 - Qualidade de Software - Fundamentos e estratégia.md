
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Qualidade de Software: fundamentos e estratégia

## Resultado de aprendizagem

Ao concluir esta nota, você vai levantar riscos, escrever critérios observáveis, planejar testes e comunicar evidências para ajudar a equipe a decidir o que corrigir e o que liberar.

![[TI do zero ao Pro - Ciclo de desenvolvimento e QA.svg]]

## 1. O que QA faz

Imagine que uma pessoa comprou um produto, mas a loja confirmou o pedido duas vezes. A equipe precisa entender o que a pessoa fez, o que o sistema mostrou e o que foi salvo. QA ajuda a definir como investigar, qual resultado seria correto e que evidência permitirá repetir o caso.

Qualidade é responsabilidade compartilhada. **QA** (Quality Assurance) melhora processos e ajuda a prevenir defeitos. Testes executados encontram falhas e reduzem incerteza. Um resultado válido descreve ambiente, versão, dados e o que foi observado; testar não prova que não existem defeitos.

Diferencie três termos:

- Um **erro humano** pode introduzir um defeito, como interpretar “confirmar pedido” de forma diferente da regra.
- Um **defeito** é uma condição incorreta em um artefato, como salvar dois pedidos para um único envio.
- Uma **falha** é o comportamento incorreto observado quando o sistema executa, como exibir duas confirmações.

Severidade descreve o impacto do defeito; prioridade organiza quando a equipe deve corrigir. Um problema visual pode ter prioridade alta se impedir uma tarefa essencial.

## 2. Testes no ciclo de desenvolvimento

A equipe pode verificar qualidade antes e depois de integrar código: refinar requisitos, revisar mudanças, testar unidade, componente, integração, sistema e aceite. Depois de alterar uma parte, testes de regressão ajudam a conferir que outros fluxos continuam funcionando. “Shift left” significa incluir qualidade mais cedo; não elimina a necessidade de testar o produto integrado.

Os sete princípios associados ao CTFL lembram limites do trabalho: testes revelam defeitos, não provam ausência; teste exaustivo é impraticável; testar cedo economiza retrabalho; defeitos tendem a se concentrar; repetir sempre os mesmos casos perde eficácia; a abordagem depende do contexto; e ausência de defeitos encontrados não garante um produto útil.

A pirâmide de testes é uma heurística: muitos testes rápidos e localizados, menos testes de integração e ainda menos testes de interface custosos. A proporção depende do produto. Caixa-preta verifica entradas e saídas; caixa-branca usa conhecimento interno da estrutura; técnicas baseadas em experiência usam investigação informada.

Você pode criar casos por classes de equivalência, valores-limite, tabelas de decisão, transições de estado e cobertura de decisões. No teste exploratório, investigue uma hipótese e mantenha notas de sessão. Priorize risco considerando impacto, probabilidade e dificuldade de detectar. Registre também o que ficou fora do escopo.

## 3. Critérios, histórias e Gherkin

Uma história descreve uma necessidade e o valor esperado, não apenas uma tela. Os critérios de aceitação tornam o comportamento verificável. A definição de pronto é um acordo da equipe, não uma prova matemática de qualidade.

Uma versão inicial de uma loja (MVP, produto mínimo viável) deve ser pequena o bastante para testar uma hipótese de valor. Isso não significa ignorar qualidade, privacidade ou risco. Defina escopo, critérios observáveis e o que fará a equipe continuar, rever ou parar a experiência.

Considere esta história: “Como cliente, quero acompanhar um pedido para saber se ele foi enviado”. Um cenário de sucesso pode ser escrito assim:

    Cenário: pedido enviado
      Dado que o pedido confirmado tem código de rastreio
      Quando a pessoa abre o acompanhamento
      Então deve ver o status e a data da última atualização

Agora varie uma condição por vez: pedido inexistente, atraso na atualização e usuário sem permissão. Gherkin ajuda equipe e negócio a conversar; ele não substitui detalhes técnicos nem revisão humana.

## 4. Planejamento e relatório

Um plano conciso registra objetivo, escopo, riscos, ambiente, dados, tipos de teste, critérios de entrada e saída, responsáveis e evidências. Para cada cenário, deixe claro o que a equipe precisa observar.

Um relato de defeito que diz “não funciona” é difícil de reproduzir. Inclua versão, ambiente, passos mínimos, resultado esperado, resultado observado, evidência sem dados pessoais e impacto. Remova passos desnecessários até localizar a menor sequência que ainda reproduz a falha.

Teste exploratório combina aprendizado e execução. Anote o que tentou, o que aconteceu e o que ainda precisa investigar para que outra pessoa consiga continuar.

Em times ágeis, qualidade participa do refinamento, planejamento, reunião diária, revisão e retrospectiva de acordo com a forma de trabalho. Scrum e Kanban organizam colaboração; nenhum ritual garante qualidade por si só. GitHub pode guardar testes e documentação com revisão de alterações.

## Prática guiada

Para um formulário de cadastro, a regra é: “a senha deve ter pelo menos 12 caracteres e a confirmação deve ser igual”. Construa os casos antes de automatizar:

| Entrada | Resultado esperado | Regra verificada |
|---|---|---|
| 11 caracteres | rejeitar | valor abaixo do limite |
| 12 caracteres e confirmação igual | aceitar se os demais critérios forem válidos | limite incluído |
| confirmação diferente | rejeitar | comparação entre campos |
| campos vazios | rejeitar | preenchimento obrigatório |
| espaços finais | aplicar a regra definida pelo produto | normalização explícita |

### Resposta comentada

A tabela testa o limite inferior e as regras de confirmação. A linha de espaços não tem resposta universal: a equipe deve decidir se remove ou preserva o espaço antes de validar. A senha não deve aparecer em logs ou capturas. Regras adicionais, como senha vazada, MFA e limite de tentativas, precisam de critérios próprios.

## Plano de desenvolvimento profissional

Escolha uma habilidade por vez: escrever critérios claros, automatizar um fluxo, analisar logs ou comunicar risco. Pratique em um exemplo pequeno, peça revisão e registre o que mudou. No currículo, diferencie estudo, experiência profissional e projeto pessoal; não apresente atividade fictícia como trabalho real.

## Fontes

- [EBAC — Qualidade de Software e grade de QA](https://ebaconline.com.br/it-start)
- [ISTQB — Certified Tester Foundation Level v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/)
- [Scrum Guide](https://scrumguides.org/scrum-guide.html)
- [GitHub Docs — repositórios](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## Próxima etapa

Use critérios e riscos para escolher automações em [[08 - Fase 2 - Qualidade de Software - Automação e integrações]].

---
