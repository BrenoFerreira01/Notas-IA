
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Analista de Dados: BI e entrega

## Resultado de aprendizagem

Preparar dados, modelar indicadores, consultar bancos e entregar um painel que ajude uma pessoa real a tomar uma decisão. BI é processo de negócio e comunicação, além de ferramenta.

## 1. Planilhas para análise

Em Excel e Google Sheets, comece por uma tabela retangular: uma linha por registro, uma coluna por atributo, cabeçalhos únicos e sem células mescladas nos dados. Valide entradas e mantenha uma aba com descrição e origem.

- **Fórmulas:** SE, funções de data e financeira, e buscas como PROCX; saiba explicar o que acontece quando não há correspondência.
- **Análise:** filtros, classificação, gráficos e tabelas dinâmicas permitem comparar grupos e períodos.
- **Automação:** macros repetem passos; revise o código gravado antes de confiar nele. Solver e Atingir Meta exploram cenários com premissas; não provam que a premissa seja correta.
- **Power Query:** conecta, limpa, combina (Merge), empilha (Append) e atualiza transformações repetíveis. Preserve a etapa original e confira contagens após junções.
- **Google Sheets:** colaboração, permissões, fórmulas, validação, comentários e complementos. Compartilhar uma planilha também pode expor dados; configure acessos com cuidado.

## 2. Modelagem e Power BI

O modelo estrela separa **fatos** (eventos mensuráveis, como linhas de venda) de **dimensões** (produto, data, região). Defina a granularidade da tabela de fatos antes de criar medidas: uma linha por pedido, item ou evento? Relacionamentos e chaves precisam respeitar essa decisão.

No Power BI, entenda a diferença entre Desktop, Service e Mobile. Os modos Import, DirectQuery e Live Connection têm custos e limites diferentes. Query Folding pode empurrar transformações para a fonte quando a combinação de conector e consulta permite; confirme o comportamento, não presuma.

DAX opera sobre modelo e contexto:

- coluna calculada é avaliada por linha no processamento;
- medida é avaliada conforme filtros do relatório;
- CALCULATE modifica o contexto; SUM soma uma coluna numérica;
- tabelas de data explícitas facilitam comparações de períodos;
- DAX Studio pode ajudar a investigar desempenho.

Exemplo conceitual de medida: receita líquida = soma da coluna de valores dos itens menos descontos, seguindo uma definição documentada. Não some totais de pedido repetidos em cada linha de item.

Use visuais que respondam à pergunta. Barras servem para comparação categórica; linha para evolução temporal; dispersão para relação entre variáveis. Filtros, segmentações, drilldown e drillthrough são úteis quando a pessoa consegue entender o contexto. Cuide de contraste, ordem de leitura, texto alternativo e layout em telas menores. Elimine decoração que compete com a mensagem.

Segurança em nível de linha (RLS) e permissões do workspace precisam ser testadas com perfis distintos. Compartilhar o link não substitui governança. Publicação pode envolver Service, gateway e atualização agendada, conforme arquitetura e licença disponíveis.

## 3. SQL para consulta e validação

SQL permite selecionar, filtrar, agrupar e relacionar registros. Esta consulta soma pedidos pagos por mês; em produção, a regra de “pago” deve coincidir com o sistema de origem:

    SELECT data_pedido, SUM(total) AS receita
    FROM pedidos
    WHERE status = 'pago'
    GROUP BY data_pedido
    ORDER BY data_pedido;

Aprenda SELECT, WHERE, ORDER BY, funções de agregação, JOIN, subconsulta e operações de escrita. Antes de UPDATE ou DELETE, use transação e uma cláusula WHERE verificada. Índices podem acelerar leituras, mas ocupam espaço e tornam escritas mais caras; avalie plano de execução e volume antes de adicionar.

## 4. Comunicação, trabalho e ferramentas

Uma conversa com stakeholder deve esclarecer decisão, público, conceito de cada indicador, frequência de atualização e critérios de sucesso. Entregue primeiro uma visão geral e permita aprofundar detalhes sem esconder definições. Apresente limitações e divergências de fonte; não prometa precisão que a base não tem.

Scrum organiza ciclos com papéis e eventos definidos; Kanban torna fluxo e bloqueios visíveis. São opções de trabalho, não garantia de agilidade. Organize pedidos em backlog, priorize valor e risco, e combine homologação antes de publicação. Versione arquivos e scripts com histórico; formatos proprietários de painel podem exigir estratégias adicionais de comparação.

Metabase e Qlik Sense são alternativas de BI, com recursos e modelos de implantação próprios. Escolha a ferramenta a partir de acesso, custo, manutenção e necessidade do público, não por uma lista de recursos.

## 5. Privacidade, LGPD e governança

Dados pessoais são informações relacionadas a pessoa identificada ou identificável; operações como coleta, uso, análise, armazenamento e compartilhamento também são tratamento. Em exercício, prefira dados sintéticos ou abertos com licença clara. Em produto real, alinhe finalidade, acesso, retenção, transparência e controles com as pessoas responsáveis por privacidade e segurança. Remover nomes não garante anonimização se a combinação de atributos ainda permitir reconhecer alguém.

RLS limita o que cada perfil vê dentro do relatório, mas não define sozinho quem pode acessar o sistema ou a fonte. Faça revisão de permissões, evite exportação excessiva e documente a linhagem. A aplicação legal depende do contexto e não deve ser inferida por quem apenas montou um painel.

## 6. Automação e escala

Pentaho Data Integration (Kettle) e Apache Hop organizam transformações e jobs; Power Query atende fluxos de análise ligados a planilhas e BI. n8n conecta gatilhos e ações para automatizar coleta ou notificação. Um workflow ainda precisa de tratamento de falha, idempotência, observabilidade e credenciais protegidas.

Em escala, Azure Data Factory pode orquestrar pipelines; Data Lake Storage organiza armazenamento em camadas; Synapse e Databricks atendem cenários analíticos distintos. Pandas é confortável em dados que cabem na memória do ambiente; PySpark distribui operações em cluster, com custo operacional e de computação. Parquet armazena dados em colunas; Delta Lake adiciona recursos transacionais sobre arquivos em lake. Não migre para big data sem medir o problema.

IA generativa pode ajudar a rascunhar consultas, resumos e visuais. Valide cálculo, filtros, contexto e privacidade antes de usar a saída. Nunca envie dados confidenciais a um serviço sem autorização e análise das regras de uso.

## Projeto final — painel operacional

Crie dados fictícios de pedidos, clientes e produtos; defina KPIs com uma pessoa usuária simulada; prepare uma tabela de fatos e dimensões; implemente três medidas; publique um painel de uma página com uma pergunta e recomendação. Entregue junto:

1. esquema e dicionário de dados;
2. consulta SQL e etapas de transformação;
3. descrição de atualização e acesso;
4. decisão que o painel apoia;
5. limitações, riscos de interpretação e próximos passos.

### Exercício e resposta

Uma junção entre pedidos e itens duplicou a receita. O pedido total aparece em cada item. Como consertar?

**Resposta:** verificar a granularidade, calcular receita a partir da tabela de itens quando a regra for item a item, ou agregar pedidos antes da junção quando precisar do total por pedido. Comparar contagem e soma antes/depois com casos conhecidos. Remover duplicatas sem entender a causa apenas oculta o problema.

## Fontes

- [EBAC — programa de Analista de Dados: planilhas, Power BI, SQL, negócio e cloud](https://ebaconline.com.br/it-start)
- [Microsoft Support — Excel](https://support.microsoft.com/en-us/excel/)
- [Google Sheets — central de ajuda](https://support.google.com/docs/table/25273?hl=pt-BR)
- [Microsoft Learn — Power BI](https://learn.microsoft.com/en-us/power-bi/)
- [Plotly Dash — documentação](https://dash.plotly.com/)
- [PostgreSQL — tutorial SQL](https://www.postgresql.org/docs/current/tutorial.html)
- [Metabase — documentação](https://www.metabase.com/docs/latest/)
- [Qlik Cloud — documentação](https://help.qlik.com/en-US/cloud-services/)
- [Apache Hop — Getting Started](https://hop.apache.org/manual/latest/getting-started/)
- [n8n — documentação](https://docs.n8n.io/)
- [Azure Data Factory — introdução](https://learn.microsoft.com/en-us/azure/data-factory/introduction)
- [Spark — PySpark Getting Started](https://spark.apache.org/docs/latest/api/python/getting_started/index.html)
- [Lei nº 13.709/2018 — LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm)
- [ANPD — perguntas frequentes sobre proteção de dados](https://www.gov.br/anpd/pt-br/acesso-a-informacao/perguntas-frequentes/perguntas-frequentes)

## Navegação

- [[03 - Fase 2 - Analista de Dados - Base e ferramentas]]
- [[00 - Comece aqui]]
