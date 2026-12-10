
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Cientista de Dados: fundamentos e preparação

## Resultado de aprendizagem

Definir uma pergunta que possa ser investigada com dados, explorar uma base, preparar atributos sem vazar informação e explicar o que um primeiro modelo pode e não pode concluir.

![[TI do zero ao Pro - Fluxo de aprendizado de máquina.svg]]

## 1. Descoberta antes do algoritmo

Ciência de dados combina contexto de negócio, análise, estatística, programação e comunicação. Comece perguntando quem tomará qual decisão e que erro é mais caro. “Usar inteligência artificial” não é uma definição de problema.

Um processo de referência:

1. definir objetivo, unidade de análise e resultado esperado;
2. obter dados com origem, licença, cobertura e consentimento adequados;
3. explorar distribuição, ausências, extremos e relações;
4. criar um conjunto de treino e um conjunto de avaliação coerentes com o uso;
5. construir uma referência simples antes de tentar modelos mais complexos;
6. avaliar erros, impactos e limites com especialistas no domínio;
7. documentar, monitorar e rever quando os dados ou a decisão mudarem.

Aprendizado supervisionado usa exemplos com uma resposta conhecida: regressão estima valor; classificação escolhe categoria. Não supervisionado procura estrutura sem rótulo conhecido, por exemplo grupos. Aprendizado por reforço otimiza ações ao observar recompensas em uma sequência, e não é a primeira ferramenta para toda pergunta.

## 2. Python para trabalho reproduzível

Pratique variáveis, tipos, condicionais, loops, funções, listas e dicionários. Depois avance para arquivos, tratamento de exceções, módulos, pacotes, scripts, programação funcional e orientação a objetos. Ambiente virtual separa dependências do projeto. Um notebook ajuda a explorar, mas extraia lógica estável para funções e registre como reproduzir.

    def taxa_conversao(concluidos: int, elegiveis: int) -> float:
        if elegiveis <= 0:
            raise ValueError("o denominador precisa ser positivo")
        return concluidos / elegiveis

Ao depurar, reduza o caso, inspecione tipos e valores intermediários e reproduza o erro. Git e GitHub registram mudanças e tornam a análise revisável; publique apenas dados e artefatos autorizados.

## 3. Exploração e comunicação

Antes de modelar, examine dimensões, faixas, frequências, valores ausentes, duplicatas e datas. Compare estatísticas com exemplos concretos. Uma média pode esconder assimetria; um gráfico pode esconder grupos diferentes. Pergunte se uma coluna está disponível no instante em que o modelo será usado.

Conte uma história curta: contexto → evidência → interpretação → recomendação → incerteza. Não escolha uma escala ou corte visual para exagerar a diferença. Anote quais comparações foram feitas e quais não foram testadas.

### BI e SQL para descoberta

Use SQL para selecionar uma amostra, cruzar fontes e contar casos antes da modelagem. Ferramentas de BI ajudam a comparar distribuições e apresentar a exploração a stakeholders. A grade da EBAC cita Looker Studio e Power BI; a documentação atual do Google voltou a chamar o primeiro produto de Data Studio em abril de 2026. O nome mudou, mas praticar filtros, fontes, gráficos e compartilhamento continua relevante.

## 4. Preparação e vazamento

Separe treino e avaliação antes de ajustar transformações. Imputação, padronização, seleção de atributos e codificação são aprendidas no treino e aplicadas ao conjunto separado. Um pipeline ajuda a repetir a sequência corretamente.

- **Ausências:** investigar mecanismo e impacto antes de preencher ou excluir.
- **Outliers:** verificar erro de registro ou evento raro real; remover sem justificativa pode apagar justamente o caso importante.
- **Categorias:** mapear valores e codificar sem supor que categorias nominais têm ordem.
- **Desbalanceamento:** acurácia pode ser alta mesmo quando a classe rara nunca é detectada. Considere precisão, recall, F1, matriz de confusão e custos.
- **Vazamento:** ocorre quando uma coluna ou uma transformação usa informação que não existiria no momento da previsão. É um dos caminhos mais comuns para uma avaliação artificialmente otimista.

## Atividade — preparar uma base fictícia de fraude

Crie 200 linhas sintéticas com horário, valor, canal e rótulo fictício de revisão. Descreva como os dados foram gerados, verifique a proporção de classes, deixe uma divisão de avaliação e registre riscos. Não use informações de cartões ou transações reais.

### Resposta comentada

Comece contando classes e comparando a taxa de revisão por canal e faixa de valor. Use uma referência que sempre prevê a classe majoritária e compare métricas, não apenas acurácia. Remova o rótulo e qualquer dado produzido depois da revisão das entradas. Se a regra que gerou rótulos sintéticos for simples, o experimento mede se o modelo aprendeu a regra artificial; não demonstra detecção de fraude no mundo real.

## Projeto da etapa

Entregue um notebook reproduzível com pergunta, dicionário de dados, exploração, decisões de tratamento, divisão de dados, uma visualização e uma breve narrativa. O projeto deve apontar origem/licença ou declarar que os dados são fictícios, além de registrar limitações e próximos passos.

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

Com os dados preparados, estude e compare modelos em [[06 - Fase 2 - Cientista de Dados - Modelos e projeto]].
