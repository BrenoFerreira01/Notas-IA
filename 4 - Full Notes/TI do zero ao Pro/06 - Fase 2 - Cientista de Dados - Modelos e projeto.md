
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Cientista de Dados: modelos e projeto

## Resultado de aprendizagem

Comparar modelos simples e avançados, escolher métricas coerentes com o problema, validar em dados separados e explicar a incerteza de uma recomendação.

## 1. Primeiros modelos

- **Regressão linear:** estima uma quantidade a partir de relações lineares. Resíduos e estabilidade das premissas importam; uma linha não explica causalidade.
- **Regressão logística:** estima uma probabilidade para classificação binária sob um modelo logístico. O limiar transforma probabilidade em decisão e deve refletir custos e capacidade operacional.
- **Bayes:** atualiza uma crença com evidência e probabilidade prévia. A forma de estimar as probabilidades e a representatividade dos dados são decisivas.
- **Árvore de decisão:** cria regras por divisões sucessivas e pode ser explicada com facilidade, mas árvores profundas tendem a se ajustar demais.
- **Random Forest:** combina várias árvores treinadas com amostras e atributos variados; costuma reduzir instabilidade, com custo de interpretação maior.
- **K-means:** separa pontos em k grupos por distância ao centro. É sensível à escala e à escolha de k; grupos encontrados não são automaticamente segmentos úteis.

## 2. Medir erro e generalização

Para regressão, MAE descreve erro absoluto médio; RMSE penaliza mais erros grandes. Para classificação, a matriz de confusão separa positivos/negativos verdadeiros e falsos. Precisão pergunta “dos alertas, quantos eram positivos?”; recall pergunta “dos positivos, quantos encontramos?”. Compare limiar, custos e proporção das classes.

Validação cruzada estima variação entre partições quando apropriado. Em dados temporais, preserve a ordem do tempo. Não use o conjunto final para escolher repetidamente hiperparâmetros. Regularização limita coeficientes ou complexidade e ajuda a reduzir sobreajuste. Padronize atributos quando o método depender de escala.

PCA combina atributos numéricos em componentes para reduzir dimensionalidade; isso pode preservar variação global e ainda perder a informação importante para o objetivo. Explique a transformação antes de interpretar componentes.

## 3. Ensembles, XGBoost e modelos de linguagem

Ensembles combinam modelos: bagging reduz parte da variância; boosting treina etapas que corrigem erros anteriores. XGBoost é uma implementação eficiente de gradient boosting com regularização e opções de tratamento de dados. Complexidade e ajuste de parâmetros não substituem uma validação bem desenhada.

Modelos de linguagem geram ou transformam texto a partir de padrões aprendidos. Uma resposta plausível pode estar errada. Avalie a tarefa com exemplos, revise citações, reduza envio de dados pessoais e proteja o sistema contra instruções embutidas em texto não confiável. Não use saída generativa como prova sem conferência humana.

## Estudo resolvido — classe rara em dados sintéticos

O exemplo gera uma base artificial para estudar o processo. A separação estratificada preserva aproximadamente a proporção das classes. O baseline prevê sempre a classe mais comum; o pipeline aprende a escala apenas dentro de cada divisão de treino.

    from sklearn.datasets import make_classification
    from sklearn.dummy import DummyClassifier
    from sklearn.linear_model import LogisticRegression
    from sklearn.metrics import classification_report, confusion_matrix
    from sklearn.model_selection import StratifiedKFold, cross_validate, train_test_split
    from sklearn.pipeline import make_pipeline
    from sklearn.preprocessing import StandardScaler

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

    baseline = DummyClassifier(strategy="most_frequent", random_state=42)
    baseline.fit(X_train, y_train)
    baseline_predictions = baseline.predict(X_test)
    print("baseline accuracy:", baseline.score(X_test, y_test))
    print("baseline matrix:")
    print(confusion_matrix(y_test, baseline_predictions))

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

    model.fit(X_train, y_train)
    predictions = model.predict(X_test)
    print(confusion_matrix(y_test, predictions))
    print(classification_report(y_test, predictions, zero_division=0))

Interprete com cuidado: a acurácia do baseline pode parecer alta porque 95% das linhas pertencem à classe majoritária, embora ele não encontre nenhum positivo. Compare recall, precisão e matriz de confusão; o limiar adequado depende do custo de falsos positivos e falsos negativos. O conjunto de teste fica reservado para a avaliação final, não para escolher parâmetros.

Como a base é sintética, o classificador só demonstra o fluxo de trabalho. Ele não prevê fraude, comportamento ou qualquer resultado do mundo real. Para um caso real, valide licenças, qualidade dos rótulos, representatividade, impacto e monitoramento.

## 4. Projeto final — segmentação de clientes fictícios

Use dados sintéticos de compras ou uma base pública com licença apropriada. Não inclua dados identificáveis. O produto é um estudo de segmentação para planejar mensagens diferentes, não uma decisão automática sobre pessoas.

1. Escreva qual ação a segmentação deve apoiar e por que grupos seriam úteis.
2. Defina unidade de análise e atributos disponíveis antes da ação.
3. Faça análise exploratória e confira valores extremos, unidades e período.
4. Compare uma regra simples com K-means; padronize atributos numéricos.
5. Avalie estabilidade em várias escolhas de k e interprete perfis com números.
6. Explique que grupos não são “tipos naturais” nem causalidade.
7. Proponha como medir benefício sem discriminar ou prejudicar clientes.

### Rubrica

| Critério | Pergunta de revisão |
|---|---|
| Problema | A recomendação leva a uma decisão concreta? |
| Dados | A origem e as limitações estão registradas? |
| Método | Há comparação com uma referência e justificativa de atributos? |
| Avaliação | A métrica responde à pergunta e há análise de erro? |
| Comunicação | O leitor entende resultado, incerteza e limite? |
| Ética | Há avaliação de privacidade, viés e risco de uso? |

### Exercício e gabarito

Um classificador marca 95% das linhas como “sem fraude”. A acurácia é 95%; isso significa que o sistema é bom?

**Gabarito:** não necessariamente. Se 95% das linhas já forem “sem fraude”, o classificador que nunca encontra uma fraude atinge a mesma acurácia. Examine matriz de confusão, recall e precisão da classe rara, custo dos falsos alertas e qualidade dos rótulos. Valide numa amostra que represente o uso futuro e confirme que não há vazamento.

## Fontes

- [EBAC — primeiros modelos, validação, PCA, ensembles e projeto](https://ebaconline.com.br/it-start)
- [scikit-learn — model selection e métricas](https://scikit-learn.org/stable/model_selection.html)
- [NIST/SEMATECH — métodos estatísticos](https://www.itl.nist.gov/div898/handbook/)
- [XGBoost — documentação](https://xgboost.readthedocs.io/en/stable/)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Navegação

- [[05 - Fase 2 - Cientista de Dados - Fundamentos e preparação]]
- [[00 - Comece aqui]]
