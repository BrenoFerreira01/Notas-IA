
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Analista de Dados: BI e entrega

## Resultado de aprendizagem

Nesta etapa, você prepara dados, modela indicadores, consulta bancos e entrega um painel que ajuda alguém a tomar uma decisão. Business Intelligence (BI) reúne processo, dados e comunicação; uma ferramenta sozinha não decide qual número importa.

## 1. Planilhas para análise

Comece por uma tabela retangular: uma linha por registro, uma coluna por atributo, cabeçalhos únicos e sem células mescladas no conjunto de dados. Antes de criar fórmulas, escreva o que cada linha representa. Se algumas linhas forem pedidos e outras forem itens de pedido, uma soma pode contar valores duas vezes.

- **Fórmulas:** SE, funções de data e financeira e buscas como PROCX. Decida também o que deve acontecer quando não há correspondência.
- **Análise:** filtros, classificação, gráficos e tabelas dinâmicas ajudam a comparar grupos e períodos.
- **Automação:** macros repetem passos. Revise o código gravado e teste em uma cópia antes de confiar nele.
- **Solver e Atingir Meta:** exploram cenários sob premissas definidas. O resultado não prova que as premissas estejam corretas.
- **Power Query:** conecta, limpa, combina (Merge), empilha (Append) e atualiza transformações repetíveis. Depois de uma junção, compare contagens e totais.
- **Google Sheets:** facilita colaboração, permissões, fórmulas, validação, comentários e complementos. Compartilhar a planilha também pode expor dados; configure o acesso.

Faça uma aba de dicionário de dados e registre a origem. Quando alguém revisar seu arquivo, essa informação explica por que uma coluna existe e como interpretar seus valores.

## 2. Modelagem e Power BI

Vamos pensar em uma pergunta simples: “Qual foi a receita por produto neste mês?” Para respondê-la, a equipe precisa saber o que cada linha representa. O **fato** guarda eventos mensuráveis, como linhas de venda; a **dimensão** descreve elementos como produto, data e região.

Esse arranjo é chamado de modelo estrela. Antes de criar uma medida, defina a granularidade da tabela de fatos: uma linha por pedido, item ou evento? Uma relação com a granularidade errada pode duplicar receita. Chaves e relações precisam respeitar essa definição.

No Power BI, Desktop é usado para criar modelos e relatórios; Service hospeda conteúdo publicado; Mobile permite visualizá-lo em dispositivos. Import, DirectQuery e Live Connection têm custos e limites diferentes. Query Folding pode enviar transformações para a fonte quando conector e consulta permitem. Confira se isso ocorreu; não presuma.

DAX opera sobre o modelo e seu contexto:

- uma **coluna calculada** é avaliada por linha durante o processamento;
- uma **medida** é calculada conforme os filtros do relatório;
- `SUM` soma uma coluna numérica;
- `CALCULATE` altera o contexto da expressão;
- uma tabela de datas explícita facilita comparações entre períodos;
- DAX Studio ajuda a investigar consultas e desempenho.

Exemplo conceitual: a receita líquida soma os valores dos itens e subtrai descontos, conforme uma regra documentada. Se o total do pedido estiver repetido em cada item, somar essa coluna contará o mesmo total várias vezes. Um modelo simples e correto vale mais que um painel cheio de medidas sem definição.

Use o visual que responde à pergunta. Barras comparam categorias; linhas mostram evolução temporal; dispersão ajuda a explorar relação entre duas variáveis. Filtros, segmentações, drilldown e drillthrough são úteis quando a pessoa entende o contexto.

Cuide de contraste, ordem de leitura, texto alternativo e tela menor. Remova elementos que competem com a mensagem.

Segurança em nível de linha (RLS) e permissões precisam ser testadas com perfis diferentes. Compartilhar um link não substitui governança. A publicação pode envolver Service, gateway e atualização agendada, de acordo com a arquitetura e a licença disponíveis.

## 3. SQL para consulta e validação

SQL permite selecionar, filtrar, agrupar e relacionar registros. Veja o caminho desta consulta no PostgreSQL:

    SELECT DATE_TRUNC('month', data_pedido) AS mes,
           SUM(total) AS receita
    FROM pedidos
    WHERE status = 'pago'
    GROUP BY mes
    ORDER BY mes;

Primeiro, `WHERE` mantém apenas os pedidos pagos. Depois, `DATE_TRUNC` agrupa as datas por mês e `SUM` soma o total de cada grupo. `ORDER BY` organiza o resultado. A regra de “pago” precisa coincidir com a origem; senão, o relatório não representa o processo real.

Pratique `SELECT`, `WHERE`, `ORDER BY`, funções de agregação, `JOIN`, subconsulta e operações de escrita. Antes de `UPDATE` ou `DELETE`, confira a condição `WHERE` e use uma transação quando o banco permitir. Índices podem acelerar leituras, mas ocupam espaço e encarecem escritas. Consulte o plano de execução antes de adicioná-los.

## 4. Comunicação, trabalho e ferramentas

Antes de montar o painel, converse com a pessoa que vai usá-lo. Defina qual decisão precisa tomar, o que significa cada indicador, com que frequência os dados atualizam e como será medido o sucesso. Entregue primeiro uma visão geral; deixe detalhes disponíveis para quem precisar aprofundar. Apresente limites e divergências em vez de prometer precisão que a base não tem.

Scrum organiza ciclos com papéis e eventos definidos. Kanban deixa fluxo e bloqueios visíveis. Nenhum método garante agilidade por conta própria. Organize pedidos em backlog, priorize valor e risco e combine homologação antes da publicação.

Metabase e Qlik Sense são alternativas de BI com recursos e formas de implantação próprias. Compare acesso, custo, manutenção e necessidade do público. Uma lista grande de funções não garante que a ferramenta se encaixe no fluxo de trabalho.

## 5. Privacidade, LGPD e governança

Dados pessoais são informações relacionadas a pessoa identificada ou identificável. Coleta, análise, armazenamento e compartilhamento também são operações de tratamento. Para exercícios, prefira dados sintéticos ou abertos com licença clara.

Em produto real, alinhe finalidade, acesso, retenção, transparência e controles com as pessoas responsáveis por privacidade e segurança. Remover nomes não garante anonimização se a combinação de atributos ainda permitir reconhecer alguém. RLS limita o que cada perfil vê no relatório, mas não define sozinho quem pode acessar o sistema ou a fonte.

Revise permissões, evite exportação excessiva e documente a linhagem. A aplicação legal depende do contexto; quem monta um painel não deve presumir sozinho que um tratamento esteja permitido.

## 6. Automação e escala

Pentaho Data Integration (Kettle) e Apache Hop organizam transformações e jobs. Power Query atende fluxos ligados a planilhas e BI. n8n conecta gatilhos e ações para automatizar coletas ou notificações. Em todos os casos, trate falhas, repetição segura, observabilidade e credenciais protegidas.

Em escala, Azure Data Factory pode orquestrar pipelines. Data Lake Storage organiza armazenamento em camadas; Synapse e Databricks atendem cenários analíticos diferentes. Pandas costuma ser confortável quando os dados cabem na memória do ambiente.

PySpark distribui operações em um cluster, com custo de computação e operação. Parquet guarda dados em colunas; Delta Lake acrescenta recursos transacionais sobre arquivos em lake.

Meça o problema antes de migrar para big data. Mais infraestrutura aumenta também o número de serviços, permissões e falhas possíveis. IA generativa pode ajudar a rascunhar consultas, resumos e visuais; confira cálculos, filtros, contexto e privacidade antes de usar a saída.

## Projeto final — painel operacional

Crie dados fictícios de pedidos, clientes e produtos. Imagine uma pessoa responsável por acompanhar a operação e confirme que ela entende cada indicador.

1. Defina KPIs e a decisão que cada um apoia.
2. Prepare uma tabela de fatos e suas dimensões.
3. Implemente três medidas e compare os resultados com casos que você consegue calcular à mão.
4. Publique um painel de uma página com uma pergunta e uma recomendação.
5. Documente esquema, origem, consulta SQL, transformações, atualização, acesso, limitações e próximos passos.

### Exercício e resposta

Uma junção entre pedidos e itens duplicou a receita. O total do pedido aparece repetido em cada item.

**Resposta:** confira a granularidade das duas tabelas. Se a pergunta for sobre receita por item, calcule a partir dos valores dos itens. Se precisar do total por pedido, agregue os itens por pedido antes de juntar com outras tabelas.

Compare contagem e soma antes e depois em casos conhecidos. Remover duplicatas sem entender a causa esconde o problema e pode apagar compras legítimas.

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

---
