
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Analista de Dados: base e ferramentas

## Resultado de aprendizagem

Ao final desta etapa, você vai conseguir transformar uma pergunta de negócio em uma análise que outra pessoa pode conferir. O trabalho começa pelo contexto e pelos dados, não pela escolha de um gráfico.

![[TI do zero ao Pro - Ciclo de dados.svg]]

## 1. Dados, contexto e ciclo de vida

Imagine que uma loja percebeu menos pedidos concluídos nesta semana. Antes de abrir uma planilha, descubra qual decisão a equipe precisa tomar. Talvez queira entender se uma mudança na tela atrapalhou as compras. Se você não souber a decisão, pode produzir um gráfico correto que não ajuda ninguém.

O ciclo de trabalho costuma seguir esta ordem: **pergunta → coleta → validação → preparação → análise → comunicação → decisão → monitoramento**. Registre a definição da métrica, o período, a população incluída, a fonte e quem mantém a informação. “Cliente ativo”, por exemplo, pode significar alguém que comprou no último mês ou alguém que abriu o aplicativo na última semana. O rótulo sozinho não define a regra.

Os dados também têm formas diferentes. Uma tabela é estruturada; JSON e XML são semiestruturados; texto e imagem podem ser não estruturados. CSV e planilhas são convenientes para compartilhar. Parquet guarda colunas de forma eficiente em análises maiores.

Bancos relacionais representam relações com tabelas; bancos NoSQL atendem outros formatos e padrões de acesso. Data warehouse prioriza análise estruturada; data lake armazena dados variados em escala; lakehouse combina ideias dos dois. Escolha depende de requisitos, custo e governança.

Antes de calcular, confira a qualidade. Procure ausência de valores, duplicatas, formatos divergentes, unidades incompatíveis e períodos que não podem ser comparados. “O dado veio do sistema” não prova que esteja correto. Governança ajuda a registrar origem, definição, acesso, retenção e histórico de transformação.

## 2. Pergunta, indicador e métrica

Uma métrica mede algo. Um KPI é uma métrica escolhida para acompanhar um objetivo prioritário. Se a loja quer aumentar a margem, a equipe pode acompanhar valor por pedido e custo variável. Mas premiar apenas quantidade de pedidos pode incentivar descontos que aumentem volume e diminuam lucro.

Escreva a pergunta antes de calcular. Depois defina numerador, denominador, período e população. Por exemplo: “Qual parcela das sessões elegíveis terminou em compra confirmada nesta semana?” Essa definição permite que outra pessoa refaça o cálculo.

- **Receita:** soma dos valores reconhecidos segundo a regra contábil combinada.
- **Margem bruta (%):** `(receita − custo direto) / receita`. Defina o que conta como custo.
- **CAC:** gastos de aquisição atribuídos divididos pelos novos clientes atribuídos ao mesmo período ou coorte.
- **LTV:** valor líquido estimado ao longo da relação com a clientela. Ele depende de hipóteses de retenção e margem; não é um valor observado com certeza.
- **Taxa operacional:** eventos concluídos divididos por eventos elegíveis. Registre os dois conjuntos.

Antes de abrir uma ferramenta, confirme quem usará a resposta, qual decisão tomará e como perceberá se o resultado está errado. Essa conversa evita criar métricas que ninguém consegue interpretar.

## 3. Python, exploração e extração

Python ajuda você a explorar e automatizar tabelas. Comece com variáveis, tipos, condicionais, loops, listas e dicionários. Depois pratique funções, arquivos, módulos, pacotes, scripts, exceções e orientação a objetos. Use programação funcional quando ela deixar uma transformação mais fácil de ler; não precisa transformar toda operação em uma função elaborada.

Suponha que você recebeu três pedidos. Primeiro confira os nomes das colunas e seus tipos. Depois agrupe por categoria e some os valores:

    import pandas as pd

    vendas = pd.DataFrame({
        "categoria": ["livros", "jogos", "livros"],
        "valor": [30.0, 80.0, 20.0],
    })
    resumo = vendas.groupby("categoria", as_index=False)["valor"].sum()
    print(resumo)

A saída mostra R$ 50 para livros e R$ 80 para jogos. O agrupamento reúne linhas com a mesma categoria; a soma calcula um total para cada grupo. Antes de interpretar, confira se a moeda é a mesma e se `valor` representa o que você pretende somar.

Em coleta de dados, prefira APIs documentadas. Se estudar uma página pública, confira termos, licença, `robots.txt`, volume e privacidade. Não contorne autenticação nem limites.

Um notebook é útil para explorar; quando a lógica estabilizar, extraia-a para funções ou scripts e registre como reproduzir. Você pode publicar no GitHub ou em uma plataforma como Kaggle somente se os dados e a licença permitirem.

## 4. Extração, transformação e carga

ETL transforma os dados antes de carregá-los no destino analítico. ELT carrega os dados brutos primeiro e transforma no ambiente de destino. Nos dois casos, registre a fonte, o horário, as regras, as falhas e a atualização.

Em APIs, cuide de autenticação, paginação, limites e respostas de erro. Guarde credenciais em um local seguro, nunca no notebook ou no Git.

Use esta sequência quando receber um arquivo:

1. Preserve a cópia original e anote a licença.
2. Confira quantidade de linhas, colunas, tipos e chaves.
3. Padronize datas, moeda e categorias.
4. Meça ausências e duplicidades antes de removê-las.
5. Justifique cada transformação e compare contagens antes e depois.
6. Valide a saída com casos cujo resultado você consegue calcular à mão.

Pandas permite repetir essas etapas. No exemplo anterior, antes de agrupar, você pode conferir se há valor ausente em `categoria` e se a coluna `valor` está numérica. Se não fizer isso, uma linha malformada pode desaparecer do resumo sem que você perceba.

## 5. Estatística e visualização para perguntas cotidianas

A média é sensível a valores extremos. A mediana costuma representar melhor o centro quando alguns valores são muito altos. Quartis mostram posições na distribuição; desvio padrão mede dispersão, mas sua interpretação depende da forma dos dados.

Correlação mostra associação linear, não prova que uma variável causou outra. Ao comparar grupos, registre tamanho da amostra, período, composição, incerteza e fatores de confusão. Uma média geral também pode esconder padrões diferentes por região ou segmento, como ocorre no paradoxo de Simpson.

Um gráfico precisa de unidade, período, origem e escala legível. Escolha a forma de acordo com a pergunta: barras para comparar categorias, linha para observar evolução temporal, dispersão para explorar relação entre duas variáveis. Dash permite criar aplicações de dados em Python, mas uma tabela estática basta quando responde à necessidade. Considere quem vai usar o painel e quem será responsável por mantê-lo.

## 6. Git para análises

Um repositório permite rastrear código e documentação. Guarde scripts, consultas e decisões; não publique dados restritos, credenciais ou cópias sem autorização. Commits pequenos ajudam a identificar o que mudou e por quê.

Ao preparar o projeto para outra pessoa, explique a origem e a licença da base, os passos de reprodução, o significado das colunas e as limitações. Se a pessoa não consegue repetir sua análise, fica difícil saber se o resultado depende dos dados, do código ou de alguma etapa manual esquecida.

## Prática guiada

Uma loja teve receita de R$ 12.000 em 100 pedidos no mês A e R$ 15.000 em 150 pedidos no mês B.

1. Calcule o valor médio por pedido em cada mês.
2. Compare receita total e média por pedido.
3. Liste o que você verificaria antes de dizer que o desempenho melhorou.

### Resposta comentada

1. No mês A, `12.000 ÷ 100 = R$ 120`. No mês B, `15.000 ÷ 150 = R$ 100`.
2. A receita total aumentou, mas o valor médio por pedido caiu. As duas medidas contam partes diferentes da história.
3. Confira margem, devoluções, sazonalidade, composição dos pedidos, custos e objetivo da equipe. Verifique também se a definição de pedido foi a mesma nos dois meses. Outras respostas podem ser válidas quando você explica a razão.

## Atividade de portfólio

Escolha uma base aberta com licença clara ou crie dados fictícios. Escreva uma pergunta, um dicionário de dados, três regras de qualidade, uma métrica e uma visualização. Publique um relatório que declare fonte, decisões de limpeza e pelo menos duas limitações. Não tente identificar pessoas.

## Fontes

- [EBAC — Analista de Dados: fundamentos, métricas, Python, ETL e estatística](https://ebaconline.com.br/it-start)
- [Tutorial oficial Python](https://docs.python.org/3/tutorial/)
- [Guia do usuário do pandas](https://pandas.pydata.org/docs/user_guide/)
- [NIST/SEMATECH e-Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/)
- [Plotly Dash — quickstart e interatividade](https://dash.plotly.com/)
- [GitHub Docs — comece um repositório](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## Próxima etapa

Leve suas métricas e regras de qualidade para [[04 - Fase 2 - Analista de Dados - BI e entrega]].

---
