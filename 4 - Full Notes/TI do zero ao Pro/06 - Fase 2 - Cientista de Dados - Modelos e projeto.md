
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Cientista de Dados: modelos e projeto

## Resultado de aprendizagem

Nesta etapa, você compara modelos simples e avançados, escolhe métricas de acordo com o problema, valida em dados separados e explica a incerteza de uma recomendação.

## 1. Primeiros modelos

Um modelo resume padrões vistos nos dados e usa esse resumo para estimar valores em novos casos. A família certa depende da pergunta, da forma dos dados e do custo de errar.

- **Regressão linear:** estima uma quantidade usando uma combinação linear de atributos. Use resíduos e conhecimento do domínio para verificar premissas; a relação encontrada não prova causalidade.
- **Regressão logística:** estima uma probabilidade para uma classificação binária. O limiar transforma probabilidade em decisão. Uma equipe que quer evitar atrasos graves pode escolher um limiar diferente de uma equipe que precisa limitar alertas.
- **Bayes:** atualiza uma crença usando evidência e uma probabilidade prévia. A estimativa das probabilidades e a representatividade da amostra influenciam o resultado.
- **Árvore de decisão:** cria regras por divisões sucessivas. É fácil de acompanhar em árvores pequenas, mas árvores profundas podem decorar os dados de treino.
- **Random Forest:** combina várias árvores treinadas com amostras e atributos variados. Isso costuma reduzir instabilidade, com custo maior para explicar a decisão de uma observação.
- **K-means:** organiza pontos em `k` grupos por distância ao centro. É sensível à escala e à escolha de `k`; os grupos encontrados não são automaticamente segmentos úteis.

Comece sempre por uma regra simples. Se um modelo complexo não melhora uma referência, seu custo adicional não tem justificativa clara.

## 2. Medir erro e generalização

A **matriz de confusão** separa previsões corretas e incorretas. Para uma classe “atraso”: falso negativo é um pedido atrasado que o modelo deixou passar; falso positivo é um pedido sinalizado que chegaria no prazo.

- **Precisão:** dos alertas emitidos, quantos eram positivos?
- **Recall:** dos casos positivos que existiam, quantos foram encontrados?
- **F1:** combina precisão e recall por média harmônica; é útil quando você precisa equilibrar as duas, mas não incorpora o custo de cada erro.

Para regressão, MAE descreve o erro absoluto médio; RMSE dá peso maior a erros grandes. Escolha a medida de acordo com a decisão que será tomada. Se errar uma previsão por dez horas for muito mais grave que errar por uma hora, RMSE pode revelar essa diferença.

Validação cruzada estima como o resultado varia entre partições quando as observações podem ser embaralhadas. Em dados temporais, preserve a ordem do tempo. Não use repetidamente o conjunto final para escolher hiperparâmetros; isso também ensina o modelo sobre a avaliação.

Regularização limita coeficientes ou complexidade para ajudar a reduzir sobreajuste. Padronize atributos quando o algoritmo depender de escala.

PCA combina atributos numéricos em componentes para reduzir dimensões. Pode preservar a variação geral e ainda perder uma característica importante para a pergunta. Explique a transformação antes de interpretar os componentes.

## 3. Ensembles, XGBoost e modelos de linguagem

Um ensemble combina vários modelos. **Bagging** usa amostras variadas para reduzir parte da instabilidade; **boosting** treina etapas que tentam corrigir erros anteriores. XGBoost implementa gradient boosting com recursos de regularização e desempenho. Complexidade e ajuste de parâmetros não substituem uma validação bem desenhada.

Modelos de linguagem geram ou transformam texto a partir de padrões aprendidos. Uma resposta plausível ainda pode estar errada. Avalie a tarefa com exemplos, confira citações, reduza o envio de dados pessoais e proteja o sistema contra instruções embutidas em texto não confiável. Não trate uma saída generativa como prova sem verificação humana.

## Estudo resolvido — classe rara em dados sintéticos

Vamos comparar um classificador com uma referência simples. A base tem 1.200 linhas e cerca de 5% de exemplos positivos. Uma regra que sempre prevê “negativo” pode acertar perto de 95% e ainda deixar passar todos os positivos. É por isso que a acurácia sozinha não responde se o modelo é útil.

Primeiro, gere dados fictícios e separe treino e avaliação. `stratify=y` preserva aproximadamente a proporção de classes nos dois conjuntos. A amostra de teste fica guardada até a avaliação final.

    from sklearn.datasets import make_classification
    from sklearn.model_selection import train_test_split

    X, y = make_classification(
        n_samples=1200,
        n_features=8,
        n_informative=4,
        n_redundant=2,
        weights=[0.95, 0.05],
        random_state=42,
    )

    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.25, stratify=y, random_state=42
    )

Agora construa o baseline. `DummyClassifier` ignora as características e prevê a classe mais frequente. Ele mostra o resultado mínimo que uma regra trivial alcançaria.

    from sklearn.dummy import DummyClassifier
    from sklearn.metrics import confusion_matrix

    baseline = DummyClassifier(strategy="most_frequent", random_state=42)
    baseline.fit(X_train, y_train)
    baseline_predictions = baseline.predict(X_test)
    print("baseline accuracy:", baseline.score(X_test, y_test))
    print(confusion_matrix(y_test, baseline_predictions))

A acurácia ficará alta porque a classe negativa domina. Na matriz, a coluna e a linha dos positivos mostram que o baseline não encontra exemplos positivos. Uma métrica isolada esconderia esse fracasso.

Em seguida, use um pipeline. O `StandardScaler` aprende a escala a partir dos dados de treino; dentro do pipeline, cada partição da validação cruzada recebe seu próprio ajuste. Isso impede que a transformação use estatísticas da parte que deveria avaliar o modelo.

    from sklearn.linear_model import LogisticRegression
    from sklearn.model_selection import StratifiedKFold, cross_validate
    from sklearn.pipeline import make_pipeline
    from sklearn.preprocessing import StandardScaler

    model = make_pipeline(
        StandardScaler(),
        LogisticRegression(class_weight="balanced", max_iter=1000),
    )
    cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
    scores = cross_validate(
        model, X_train, y_train, cv=cv,
        scoring=["precision", "recall", "f1"],
    )
    for metric in ["precision", "recall", "f1"]:
        print(metric, scores[f"test_{metric}"].mean())

`class_weight="balanced"` aumenta a importância da classe rara durante o ajuste. Isso pode ajudar o recall e também aumentar falsos positivos; confira a matriz de confusão e os custos operacionais. A validação cruzada serve para comparar escolhas usando só treino.

Por fim, ajuste o modelo nos dados de treino e faça a avaliação reservada:

    from sklearn.metrics import classification_report

    model.fit(X_train, y_train)
    predictions = model.predict(X_test)
    print(confusion_matrix(y_test, predictions))
    print(classification_report(y_test, predictions, zero_division=0))

Compare precisão, recall e F1 com o baseline. Escolha um limiar somente depois de discutir o custo de falsos positivos e falsos negativos. Como os dados são sintéticos, o exercício demonstra o fluxo de avaliação; ele não identifica fraude nem prevê resultados do mundo real.

## 4. Projeto final — segmentação de clientes fictícios

Use dados sintéticos de compras ou uma base pública com licença apropriada. Não inclua informações identificáveis. O resultado é um estudo para apoiar mensagens mais relevantes, não uma decisão automática sobre pessoas.

1. Escreva qual ação a segmentação deve apoiar e por que grupos seriam úteis.
2. Defina a unidade de análise e atributos que estariam disponíveis antes da ação.
3. Explore a base; confira extremos, unidades, período e valores ausentes.
4. Compare uma regra simples com K-means e padronize atributos numéricos.
5. Avalie a estabilidade em várias escolhas de `k` e descreva os perfis com números.
6. Explique que grupos não são “tipos naturais” nem evidência de causa.
7. Proponha como medir benefício sem discriminar ou prejudicar clientes.

### Rubrica

| Critério | Pergunta de revisão |
|---|---|
| Problema | A recomendação leva a uma decisão concreta? |
| Dados | A origem e as limitações estão registradas? |
| Método | Há comparação com uma referência e justificativa dos atributos? |
| Avaliação | A métrica responde à pergunta e há análise de erro? |
| Comunicação | O leitor entende resultado, incerteza e limite? |
| Ética | Há avaliação de privacidade, viés e risco de uso? |

### Exercício e gabarito

Um classificador marca 95% das linhas como “sem fraude”. A acurácia é 95%; isso significa que o sistema é bom?

**Gabarito:** não necessariamente. Se 95% das linhas já forem “sem fraude”, um modelo que nunca encontra fraude chega à mesma acurácia. Examine matriz de confusão, recall e precisão da classe rara, custo dos alertas incorretos e qualidade dos rótulos. Valide numa amostra que represente o uso futuro e confirme que não há vazamento.

## Fontes

- [EBAC — primeiros modelos, validação, PCA, ensembles e projeto](https://ebaconline.com.br/it-start)
- [scikit-learn — model selection e métricas](https://scikit-learn.org/stable/model_selection.html)
- [NIST/SEMATECH — métodos estatísticos](https://www.itl.nist.gov/div898/handbook/)
- [XGBoost — documentação](https://xgboost.readthedocs.io/en/stable/)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Navegação

- [[05 - Fase 2 - Cientista de Dados - Fundamentos e preparação]]
- [[00 - Comece aqui]]

---
