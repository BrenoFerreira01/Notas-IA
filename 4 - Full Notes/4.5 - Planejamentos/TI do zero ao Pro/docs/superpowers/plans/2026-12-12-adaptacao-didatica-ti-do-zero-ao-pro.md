# Plano: adaptação didática do TI do zero ao Pro

**Design:** `../specs/2026-12-12-adaptacao-didatica-design.md`

## Objetivo

Aprimorar a explicação e o ritmo de aprendizagem nas 18 notas do curso, mantendo a estrutura e a grade já aprovadas.

## Restrições globais

- Editar as notas existentes em `4 - Full Notes/TI do zero ao Pro/`.
- Preservar títulos, cabeçalhos do vault, tags, links, diagramas, fontes, grade e projetos.
- Não acrescentar perguntas no fim das notas e não copiar frases ou material dos sites de referência.
- Usar PT-BR direto e acolhedor, períodos curtos, jargão explicado, exemplos em etapas e foco no porquê e no funcionamento.
- Toda alteração de conteúdo deve manter precisão técnica; não substituir atividades por texto motivacional.

## Tarefas

### Task 1 — aplicar o ritmo à introdução e à Fase 1

**Arquivos:** `00 - Comece aqui.md`, `01 - Fase 1 - Pensamento computacional e lógica.md`, `02 - Fase 1 - Exploração das áreas de TI.md`.

- [x] Reescrever orientações de estudo como uma primeira sessão demonstrada em passos concretos.
- [x] Fazer a nota de lógica progredir de situação → regra → solução comentada → conferência → variação de prática.
- [x] Explicar cada área de TI por uma situação comum, decisões do profissional e colaboração com outras áreas.
- [x] Manter os gabaritos, trilhas e projetos existentes.

### Task 2 — melhorar a sequência de Dados

**Arquivos:** `03 - Fase 2 - Analista de Dados - Base e ferramentas.md`, `04 - Fase 2 - Analista de Dados - BI e entrega.md`, `05 - Fase 2 - Cientista de Dados - Fundamentos e preparação.md`, `06 - Fase 2 - Cientista de Dados - Modelos e projeto.md`.

- [x] Explicar com exemplos o caminho da pergunta ao indicador, à análise e à decisão.
- [x] Tornar as etapas de limpeza, exploração e modelagem visíveis e reproduzíveis.
- [x] Explicar métricas, vieses, limites e efeitos das escolhas sobre decisões reais.
- [x] Preservar os exemplos de classificação, projetos e referências.

### Task 3 — melhorar o percurso de QA

**Arquivos:** `07 - Fase 2 - Qualidade de Software - Fundamentos e estratégia.md`, `08 - Fase 2 - Qualidade de Software - Automação e integrações.md`, `09 - Fase 2 - Qualidade de Software - DevOps e projeto.md`.

- [x] Levar um requisito a critérios de aceitação, casos de teste, execução e relatório.
- [x] Explicar o papel de cada ferramenta sem reduzir o tema a comandos isolados.
- [x] Fazer as práticas orientarem o que observar e como registrar evidência.
- [x] Preservar limites de segurança, prática de carga local, projeto e rubrica.

### Task 4 — tornar a base web e o caminho Python mais demonstrativos

**Arquivos:** `10 - Fase 2 - Base web compartilhada.md`, `11 - Fase 2 - Full Stack Python - Python e ambiente.md`, `12 - Fase 2 - Full Stack Python - Django e APIs.md`, `13 - Fase 2 - Full Stack Python - Docker e entrega.md`.

- [x] Explicar requisição/resposta e percurso de dados de navegador até banco e volta.
- [x] Expandir exemplos de Python, HTTP, ORM, API e contêiner em passos verificáveis.
- [x] Conectar escolhas de desenvolvimento a manutenção, acessibilidade, segurança e operação.
- [x] Preservar o pré-requisito compartilhado e os projetos da trilha.

### Task 5 — tornar o caminho Java mais gradual

**Arquivos:** `14 - Fase 2 - Full Stack Java - Java e orientação a objetos.md`, `15 - Fase 2 - Full Stack Java - Design e testes.md`, `16 - Fase 2 - Full Stack Java - Persistência.md`, `17 - Fase 2 - Full Stack Java - Aplicações e sistemas.md`.

- [x] Guiar da primeira classe até organização, testes, persistência e entrega.
- [x] Usar exemplos comentados para justificar composição, testes, SQL/JPA e arquitetura.
- [x] Explicar decisões e trade-offs dos algoritmos e do projeto de API.
- [x] Preservar exemplos resolvidos, projeto e limites de tópicos avançados.

### Task 6 — auditoria editorial completa

**Arquivos:** todas as 18 notas; este plano.

- [x] Confirmar preservação da grade, das cinco trilhas, projetos, fontes, imagens e links internos.
- [x] Confirmar que os parágrafos permanecem curtos, o jargão é explicado e as instruções falam diretamente com a pessoa.
- [x] Confirmar que há progressão da explicação para exemplo e prática em todas as trilhas.
- [x] Confirmar que nenhuma nota termina com perguntas acrescentadas.
- [x] Registrar as conclusões da revisão neste plano.

## Foco de revisão

- Simplificação excessiva que retire precisão, ressalvas ou limitações.
- Exemplos de uma trilha que alterem a grade ou dependam de conhecimentos não explicados.
- Gabaritos que mostrem só o resultado, sem o raciocínio.
- Alteração acidental de cabeçalho, links Obsidian, embeds, fontes ou limites de segurança.
- Perguntas no fim de nota em desacordo com o pedido.

## Registro de execução

- Pesquisa concluída: guias de contribuição do freeCodeCamp e página de depoimentos do curso.dev consultados em 12.12.2026.
- Estratégia: revisão direta das notas, preservando sua arquitetura e aprofundando a condução didática.


## Resultado da revisão

- As 18 notas foram revisadas no lugar; a grade, as cinco trilhas, os projetos, as fontes, as tags e a sequência de navegação foram preservados.
- As explicações agora conduzem de situação a conceito, exemplo comentado e prática; instruções usam voz direta e definem termos técnicos antes de depender deles.
- O freeCodeCamp foi consultado por seus guias oficiais de desafios, aulas teóricas e oficinas. Os depoimentos públicos do curso.dev serviram para orientar clareza, profundidade, compreensão de mecanismos e contexto de trabalho. Nenhuma frase dos sites foi reutilizada.
- O pedido de não acrescentar perguntas ao final foi seguido; as notas continuam terminando com navegação ou próxima etapa.
- A revisão independente encontrou uma incoerência entre notas e preços na atividade de lógica e um risco de inclusão de `.env` no `COPY . .` do exemplo Docker. Ambos foram corrigidos.
- Auditoria estrutural: 18/18 notas; cabeçalhos, tags, fontes, wikilinks e cinco embeds conferidos; nenhum link interno ou imagem pendente e nenhuma nota termina com interrogação. A renderização no Reading View não foi conferida.
