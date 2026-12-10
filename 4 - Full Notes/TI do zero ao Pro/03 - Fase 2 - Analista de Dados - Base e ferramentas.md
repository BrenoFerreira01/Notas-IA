
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Analista de Dados: base e ferramentas

## Resultado de aprendizagem

Transformar uma pergunta de negócio em uma análise que outra pessoa consegue conferir. O trabalho começa pelo contexto e pelos dados, não pela escolha de um gráfico.

![[TI do zero ao Pro - Ciclo de dados.svg]]

## 1. Dados, contexto e ciclo de vida

Uma pessoa analista ajuda equipes a decidir com dados. Em projetos pequenos, pode importar um CSV e responder perguntas; em organizações maiores, trabalha com engenharia, governança e BI. Analista, cientista e engenheiro de dados se complementam, mas os cargos variam de empresa para empresa.

O ciclo comum é **pergunta → coleta → validação → preparação → análise → comunicação → decisão → monitoramento**. Registre a definição da métrica, período, população, fonte e responsável. O mesmo nome, como “cliente ativo”, pode representar regras diferentes.

Dados podem ser estruturados (tabela), semiestruturados (JSON/XML) ou não estruturados (texto/imagem). CSV e planilhas são convenientes; Parquet é um formato colunar comum em análise em larga escala. Bancos relacionais modelam relações com tabelas; bancos NoSQL atendem outros formatos e padrões de acesso. Data warehouse prioriza análise estruturada; data lake armazena dados variados em escala; lakehouse combina ideias dos dois. A escolha depende de requisitos, custo e governança.

Qualidade de dados inclui completude, validade, consistência, unicidade e atualidade. Antes de calcular, procure valores ausentes, duplicatas, formatos divergentes, unidades e períodos incomparáveis. Governança documenta definições, linhagem, acesso e retenção. “O dado veio do sistema” não prova que seja correto.

## 2. Pergunta, indicador e métrica

Uma métrica mede algo; um KPI é uma métrica escolhida para acompanhar um objetivo prioritário. Uma árvore de métricas liga objetivo a medidas observáveis. Exemplo: aumentar margem pode depender de receita média por pedido e custo variável. Mudanças num indicador podem revelar incentivo ruim: premiar quantidade de chamados fechados pode reduzir a qualidade das respostas.

Exemplos, com definições explícitas:

- **Receita:** soma dos valores reconhecidos segundo uma regra contábil combinada.
- **Margem bruta (%):** (receita − custo direto) / receita. Defina o que conta como custo.
- **CAC:** gastos de aquisição atribuídos / novos clientes atribuídos ao mesmo período ou coorte.
- **LTV:** valor líquido estimado ao longo da relação com o cliente; depende de hipóteses de retenção e margem, não é uma observação certa.
- **Taxa operacional:** eventos concluídos / eventos elegíveis, sempre com numerador e denominador registrados.

Faça perguntas antes de abrir a ferramenta: qual decisão será tomada? Quem usará a resposta? Qual período e população? O que excluir? Como saber se o resultado está errado?

## 3. Python, exploração e extração

Para análise, pratique variáveis, tipos, condicionais, loops, listas e dicionários, depois funções, arquivos, módulos, pacotes, scripts, exceções, orientação a objetos e programação funcional quando fizerem o código mais legível. Automatize trabalho repetido sem esconder a regra.

Em atividades de coleta, prefira APIs documentadas. Se uma página pública for usada para estudo, confira termos, licença, robots.txt, volume e privacidade; não contorne autenticação nem limites. Um notebook de análise pode ser publicado em GitHub ou numa plataforma de notebooks, como Kaggle, desde que dados e licença permitam.

## 4. Extração, transformação e carga

**ETL** transforma antes de carregar no destino analítico; **ELT** carrega dados brutos e transforma no próprio ambiente de destino. Um pipeline reprodutível precisa registrar fonte, horário, regras de limpeza, falhas e atualização. Em APIs, trate autenticação por segredo seguro, paginação, limites e respostas de erro; não copie tokens para o notebook ou para o Git.

Roteiro de limpeza:

1. preservar a cópia original e a licença;
2. conferir linhas, colunas, tipos e chaves;
3. padronizar datas, moeda e categorias;
4. medir ausências e duplicidades antes de removê-las;
5. justificar cada transformação e comparar contagens antes/depois;
6. validar a saída com exemplos conhecidos.

Python e pandas permitem automatizar tabelas. A lógica abaixo conta vendas por categoria; antes de usar uma ferramenta real, confirme o nome das colunas e trate dados ausentes:

    import pandas as pd

    vendas = pd.DataFrame({
        "categoria": ["livros", "jogos", "livros"],
        "valor": [30.0, 80.0, 20.0],
    })
    resumo = vendas.groupby("categoria", as_index=False)["valor"].sum()
    print(resumo)

## 5. Estatística e visualização para perguntas cotidianas

Média é sensível a valores extremos; mediana descreve o centro de forma mais robusta em distribuições assimétricas. Quartis mostram posição; desvio padrão mede dispersão sob uma interpretação que depende da distribuição. Correlação descreve associação linear, não prova que uma variável causou outra.

Ao comparar grupos, registre tamanho da amostra, período, composição, incerteza e possíveis fatores de confusão. Uma amostra pequena pode oscilar bastante; uma média total pode esconder diferenças entre regiões ou segmentos (paradoxo de Simpson). Um gráfico precisa de unidade, período, origem e escala legível.

Uma visualização interativa deve permitir explorar sem esconder a conclusão. Dash é uma opção Python para compor aplicações de dados; uma tabela ou gráfico estático é suficiente quando atende à pergunta. Escolha pela necessidade do público e pelo custo de manter.

## 6. Git para análises

Um repositório permite rastrear código e documentação. Guarde scripts, consultas e decisões; não publique dados restritos, arquivos com credenciais ou cópias não autorizadas. Commits pequenos e mensagens claras facilitam revisar alterações. Para projetos de dados, explique origem e licença da base, passos de reprodução e limitações.

## Prática guiada

Uma loja teve receita de R$ 12.000 em 100 pedidos no mês A e R$ 15.000 em 150 pedidos no mês B.

1. Calcule o valor médio por pedido em cada mês.
2. Diga por que não é possível concluir que o desempenho melhorou.
3. Sugira três verificações para a base de pedidos.

### Resposta comentada

1. Mês A: 12.000 / 100 = R$ 120. Mês B: 15.000 / 150 = R$ 100.
2. Receita total aumentou, mas o valor médio caiu. Faltam margem, devoluções, sazonalidade, composição dos pedidos, custos e objetivo da equipe.
3. Conferir duplicatas por pedido, valores negativos/ausentes, status incluídos e consistência de datas e moeda. Outras respostas podem ser válidas se justificadas.

## Atividade de portfólio

Escolha uma base aberta com licença clara ou crie dados fictícios. Escreva uma pergunta, dicionário de dados, três regras de qualidade, uma métrica e uma visualização. Publique um relatório que declare fonte, decisões de limpeza e pelo menos duas limitações. Não tente identificar pessoas.

## Fontes

- [EBAC — Analista de Dados: fundamentos, métricas, Python, ETL e estatística](https://ebaconline.com.br/it-start)
- [Tutorial oficial Python](https://docs.python.org/3/tutorial/)
- [Guia do usuário do pandas](https://pandas.pydata.org/docs/user_guide/)
- [NIST/SEMATECH e-Handbook of Statistical Methods](https://www.itl.nist.gov/div898/handbook/)
- [Plotly Dash — quickstart e interatividade](https://dash.plotly.com/)
- [GitHub Docs — comece um repositório](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## Próxima etapa

Leve as métricas e as regras de qualidade para [[04 - Fase 2 - Analista de Dados - BI e entrega]].
