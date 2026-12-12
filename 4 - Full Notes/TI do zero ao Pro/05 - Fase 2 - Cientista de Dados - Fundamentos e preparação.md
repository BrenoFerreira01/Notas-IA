
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Cientista de Dados: fundamentos e preparação

## Resultado de aprendizagem

Ao concluir esta etapa, você vai formular uma pergunta que possa ser investigada com dados, explorar uma base, preparar atributos sem vazar informação e explicar o que um primeiro modelo pode ou não concluir.

![[TI do zero ao Pro - Fluxo de aprendizado de máquina.svg]]

## 1. Descoberta antes do algoritmo

Uma loja quer reduzir atrasos nas entregas e pede “um modelo de inteligência artificial”. Antes de escolher algoritmo, descubra qual decisão a equipe quer melhorar. Pode ser priorizar pedidos para acompanhamento ou rever uma modalidade de transporte. Sem essa decisão, não existe critério para dizer se o modelo ajudou.

Use este processo como mapa:

1. Defina objetivo, unidade de análise e resultado esperado.
2. Confirme origem, licença, cobertura e permissão de uso dos dados.
3. Explore distribuição, ausências, valores extremos e relações.
4. Prepare treino e avaliação de acordo com o uso real.
5. Comece com uma referência simples antes de tentar modelos mais complexos.
6. Avalie erros, impactos e limites com pessoas que conhecem o domínio.
7. Documente, monitore e reveja a solução quando dados ou decisões mudarem.

Aprendizado supervisionado usa exemplos com resposta conhecida. Regressão estima um valor, como tempo de entrega; classificação escolhe uma categoria, como “atrasou” ou “não atrasou”. Aprendizado não supervisionado procura estrutura sem rótulos, como grupos de pedidos com características parecidas. Aprendizado por reforço otimiza ações por recompensas ao longo do tempo; não é a ferramenta inicial para toda pergunta.

## 2. Python para trabalho reproduzível

Pratique variáveis, tipos, condicionais, loops, funções, listas e dicionários. Depois avance para arquivos, exceções, módulos, pacotes, scripts, programação funcional e orientação a objetos. Um ambiente virtual separa dependências do projeto. Um notebook ajuda a explorar, mas extraia a lógica estável para funções e explique como reproduzi-la.

Esta função calcula uma taxa e protege um caso importante: não existe uma taxa definida quando o denominador é zero.

    def taxa_conversao(concluidos: int, elegiveis: int) -> float:
        if elegiveis <= 0:
            raise ValueError("o denominador precisa ser positivo")
        return concluidos / elegiveis

Na chamada `taxa_conversao(20, 100)`, o resultado é `0.2`, ou 20%. Ao depurar, reduza o caso, inspecione tipos e valores intermediários e reproduza o erro. Git e GitHub registram mudanças e facilitam revisão; publique apenas dados e artefatos autorizados.

## 3. Exploração e comunicação

Antes de modelar, examine quantidades, faixas, frequências, ausências, duplicatas e datas. Escolha algumas linhas e confirme se os números resumidos fazem sentido nelas. Uma média pode esconder assimetria; um gráfico pode esconder grupos diferentes. Verifique também se cada coluna estará disponível no instante em que a previsão for usada.

Conte o resultado nesta ordem: contexto → evidência → interpretação → recomendação → incerteza. Não escolha uma escala ou um recorte visual para exagerar uma diferença. Anote quais comparações foram feitas e quais ficaram fora da análise.

### BI e SQL para descoberta

SQL ajuda a selecionar amostras, cruzar fontes e contar casos antes de modelar. Ferramentas de BI ajudam você a comparar distribuições e apresentar a exploração a stakeholders.

A grade da EBAC cita Looker Studio e Power BI. A documentação atual do Google informa que o primeiro produto voltou a se chamar Data Studio em abril de 2026. O nome mudou; praticar fontes, filtros, gráficos e compartilhamento continua relevante.

## 4. Preparação e vazamento

Considere que você quer prever se um pedido atrasará. A data de entrega real só existe depois que o pedido chega. Se ela aparecer entre as entradas do modelo, ele verá a resposta durante o treinamento. A avaliação parecerá ótima, mas a informação não estará disponível quando a equipe precisar prever.

Esse problema é chamado **vazamento de dados**. Para reduzi-lo, siga esta ordem:

1. Separe dados de treino e avaliação antes de ajustar transformações.
2. Aprenda imputação, padronização, seleção de atributos e codificação apenas com treino.
3. Aplique as mesmas transformações à amostra separada, sem recalculá-las nela.
4. Confirme que cada atributo existiria no momento real da previsão.
5. Use um pipeline para manter a sequência reproduzível.

Outras decisões também exigem cuidado:

- **Ausências:** investigue como surgiram e qual o impacto antes de preencher ou excluir.
- **Outliers:** confira se é erro de registro ou evento raro real; remover sem justificativa pode apagar o caso mais importante.
- **Categorias:** mapeie os valores e não suponha que categorias nominais tenham uma ordem.
- **Desbalanceamento:** acurácia pode ser alta mesmo se o modelo nunca detectar a classe rara. Examine precisão, recall, F1 e matriz de confusão.
- **Vazamento:** ocorre quando uma transformação usa informação que não existiria no momento da previsão.

## Atividade — preparar uma base fictícia de fraude

Crie 200 linhas sintéticas com horário, valor, canal e rótulo fictício de revisão. Descreva como os dados foram gerados e confira a proporção entre classes. Separe uma amostra para avaliação, registre riscos e não use cartões ou transações reais.

### Resposta comentada

Comece contando as classes. Compare a taxa de revisão por canal e faixa de valor. Depois estabeleça uma referência que sempre prevê a classe majoritária e avalie mais que acurácia.

Remova o rótulo e qualquer dado produzido depois da revisão das entradas. Se a regra que gerou os rótulos sintéticos for simples, o experimento mede se o modelo aprendeu a regra artificial. Ele não demonstra detecção de fraude no mundo real.

## Projeto da etapa

Entregue um notebook reproduzível com pergunta, dicionário de dados, exploração, decisões de tratamento, divisão de dados, uma visualização e uma narrativa curta. Declare a origem e a licença, ou informe que os dados são fictícios. Registre limitações e próximos passos.

## Fontes

- [EBAC — Ciência de Dados: descoberta, Python, estatística e preparação](https://ebaconline.com.br/it-start)
- [Tutorial Python](https://docs.python.org/3/tutorial/)
- [pandas — guia do usuário](https://pandas.pydata.org/docs/user_guide/)
- [scikit-learn — primeiros passos](https://scikit-learn.org/stable/getting_started.html)
- [Google Cloud — Data Studio (antigo Looker Studio)](https://docs.cloud.google.com/data-studio/welcome)
- [Microsoft Learn — Power BI](https://learn.microsoft.com/en-us/power-bi/)
- [PostgreSQL — tutorial SQL](https://www.postgresql.org/docs/current/tutorial.html)
- [GitHub Actions — conceitos de automação](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [Kaggle — documentação de notebooks](https://www.kaggle.com/docs/notebooks)
- [NIST — AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Próxima etapa

Com os dados preparados, compare modelos e métricas em [[06 - Fase 2 - Cientista de Dados - Modelos e projeto]].

---
