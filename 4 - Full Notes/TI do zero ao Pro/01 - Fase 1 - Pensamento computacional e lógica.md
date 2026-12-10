
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 1 — pensamento computacional e lógica

## Resultado de aprendizagem

Ao concluir esta etapa, você deve conseguir pegar um problema pequeno, separar entradas e saídas, escrever passos finitos, testar casos comuns e traduzir a solução entre Portugol e uma linguagem de programação. A lógica é transferível; a sintaxe muda.

## 1. Comece pelo problema

Pensamento computacional é organizar um problema de modo que uma pessoa consiga descrever uma solução precisa:

1. **Decompor:** dividir uma tarefa grande em partes. Para calcular uma conta de restaurante, separe itens, subtotal, taxa e total.
2. **Reconhecer padrões:** comparar casos e perceber regras repetidas.
3. **Abstrair:** manter os dados importantes e deixar detalhes irrelevantes fora do modelo.
4. **Definir um algoritmo:** ordenar instruções, decisões e repetições para chegar ao resultado.

Um algoritmo tem entradas, processamento e saídas. A receita fica incompleta se não disser o que fazer com valores ausentes ou inválidos; trate exceções como parte do problema.

## 2. Variáveis, tipos e operações

Uma variável associa um nome a um valor. Tipos comuns são inteiro, real, texto e lógico. Escolher o tipo certo evita erros como somar texto como se fosse número ou dividir por zero sem tratar o caso.

    algoritmo "media"
    var
      nota1, nota2, media: real
    inicio
      nota1 <- 8
      nota2 <- 6
      media <- (nota1 + nota2) / 2
      escreva(media)
    fim

Operadores aritméticos calculam; comparações produzem verdadeiro/falso; operadores lógicos combinam condições. Use parênteses quando a ordem não estiver evidente.

## 3. Decisões e repetição

Uma condição escolhe um caminho. Uma repetição executa um bloco enquanto existir trabalho. Defina sempre como a repetição termina.

    se idade >= 18 entao
      escreva("maior de idade")
    senao
      escreva("menor de idade")
    fimse

    total <- 0
    para i de 1 ate 3 faca
      total <- total + i
    fimpara
    escreva(total)  // 6

Loops que nunca alteram a condição de parada podem não terminar. Teste limite inferior, limite superior e lista vazia.

## 4. Funções e coleções

Uma função nomeia uma tarefa, recebe parâmetros e pode devolver um resultado. Uma lista guarda uma sequência; um dicionário relaciona chaves e valores.

    funcao dobro(numero: inteiro): inteiro
      retorne numero * 2
    fimfuncao

    precos <- [12.50, 8.00, 4.50]
    produto["nome"] <- "caderno"
    produto["preco"] <- 12.50

Separe funções quando elas tiverem um propósito claro, como validar entrada ou calcular total. Funções pequenas são mais fáceis de testar e reutilizar.

## 5. Da ideia a um teste

Antes de programar, escreva casos de exemplo:

| Entrada | Regra esperada | Saída |
|---|---|---|
| 0 °C | multiplicar por 9/5 e somar 32 | 32 °F |
| 100 °C | mesma regra | 212 °F |
| −40 °C | ponto em que escalas se cruzam | −40 °F |

Pseudocódigo:

    ler celsius
    fahrenheit <- celsius * 9 / 5 + 32
    escrever fahrenheit

Em Python:

    def celsius_para_fahrenheit(celsius: float) -> float:
        return celsius * 9 / 5 + 32

    print(celsius_para_fahrenheit(0))  # 32.0

Em Java:

    static double celsiusParaFahrenheit(double celsius) {
        return celsius * 9.0 / 5.0 + 32.0;
    }

Os nomes e delimitadores diferem, mas as três soluções implementam a mesma regra. O uso de 9.0 em Java deixa explícita a divisão real.

## Prática guiada

1. Escreva em Portugol um algoritmo que receba três preços e calcule a média.
2. Adicione uma condição: se a média for maior ou igual a 7, exiba “meta atingida”; caso contrário, “revisar”.
3. Converta cada valor da lista 18, 22, 31 para Fahrenheit usando uma repetição.
4. Antes de consultar o gabarito, escreva um caso de teste para valor negativo e outro para valor-limite.

### Respostas comentadas

1. Inicialize soma com zero, leia os três preços, some-os e divida por 3. A soma deve acontecer antes da divisão.
2. Compare media >= 7. A condição fala de uma regra de negócio, não de uma garantia de que a pessoa domina todo o conteúdo.
3. Para cada c da lista, calcule c * 9 / 5 + 32. Resultados: 64,4 °F; 71,6 °F; 87,8 °F.
4. A conversão aceita negativos pela fórmula; −40 °C retorna −40 °F. Se o domínio do problema proibir negativos, essa validação precisa ser especificada separadamente.

## Mini projeto

Crie uma calculadora de orçamento: recebe preço de três itens e um percentual de desconto; exibe subtotal, desconto em reais e total. Inclua uma entrada inválida e documente sua decisão. Faça uma versão em Portugol e outra em Python ou Java.

## Fontes

- [Programa público da EBAC — pensamento computacional e Portugol](https://ebaconline.com.br/it-start)
- [Manual comunitário do Portugol Studio](https://diegopn.github.io/potoo-site/manual/portugol/)
- [Tutorial oficial Python — controle de fluxo e funções](https://docs.python.org/3/tutorial/controlflow.html)
- [Dev.java — primeiros passos](https://dev.java/learn/)

## Próxima etapa

Use esta lógica nas atividades exploratórias de [[02 - Fase 1 - Exploração das áreas de TI]].
