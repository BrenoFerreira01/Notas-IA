
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 1 — pensamento computacional e lógica

## Resultado de aprendizagem

Ao concluir esta etapa, você vai conseguir pegar um problema pequeno, separar entradas e saídas, escrever passos finitos, testar casos comuns e traduzir a solução entre Portugol e uma linguagem de programação. A lógica transfere entre linguagens; a sintaxe muda.

## 1. Comece pelo problema

Imagine que uma loja quer calcular o total de uma compra com três produtos. Antes de escolher uma linguagem, esclareça o que entra e o que precisa sair:

- **Entradas:** os três preços.
- **Processamento:** somar os preços.
- **Saída:** o total a pagar.

Essa separação evita começar a programar antes de entender a tarefa. Se depois surgir um desconto, você pode adicioná-lo como uma nova regra sem misturar as partes.

Pensamento computacional organiza um problema para que uma pessoa consiga descrever uma solução precisa:

1. **Decompor:** dividir uma tarefa grande em partes menores, como separar subtotal, desconto e total.
2. **Reconhecer padrões:** observar regras que se repetem. O mesmo cálculo de desconto pode ser aplicado a qualquer produto.
3. **Abstrair:** manter os dados importantes e deixar detalhes que não mudam o cálculo fora do modelo.
4. **Definir um algoritmo:** ordenar instruções, decisões e repetições para chegar ao resultado.

Um algoritmo precisa dizer como tratar valores ausentes ou inválidos. Por exemplo, “calcule a média” ainda não informa o que fazer quando não há nenhuma nota. Esse caso também faz parte da definição do problema.

## 2. Variáveis, tipos e operações

Uma variável associa um nome a um valor. No exemplo abaixo, `nota1` representa a primeira nota e `media` guarda o resultado que calculamos. Tipos comuns são inteiro, real, texto e lógico.

    algoritmo "media"
    var
      nota1, nota2, media: real
    inicio
      nota1 <- 8
      nota2 <- 6
      media <- (nota1 + nota2) / 2
      escreva(media)
    fim

Acompanhe o cálculo antes de executar: `8 + 6` resulta em `14`; dividir `14` por `2` resulta em `7`. Os parênteses deixam explícito que somamos antes de dividir. Se você dividir a primeira nota por dois e depois somar a segunda, terá implementado outra regra.

Operadores aritméticos calculam; comparações produzem verdadeiro ou falso; operadores lógicos combinam condições. Escolha tipos que representem os dados: um preço precisa aceitar centavos, então use um tipo real.

## 3. Decisões e repetição

Uma condição escolhe um caminho. Aqui, a regra decide se a média atingiu o mínimo de 7:

    se media >= 7 entao
      escreva("meta atingida")
    senao
      escreva("revisar")
    fimse

A comparação `>=` inclui o próprio valor 7. Se a regra fosse `media > 7`, uma média exatamente igual a 7 cairia no outro caminho. Um símbolo pode mudar a regra de negócio, por isso teste o limite.

Uma repetição executa o mesmo bloco enquanto houver trabalho. Neste exemplo, somamos os números de 1 a 3:

    total <- 0
    para i de 1 ate 3 faca
      total <- total + i
    fimpara
    escreva(total)  // 6

Você pode acompanhar o estado da variável em cada passagem:

| Passagem | `i` | `total` antes | `total` depois |
|---|---:|---:|---:|
| 1 | 1 | 0 | 1 |
| 2 | 2 | 1 | 3 |
| 3 | 3 | 3 | 6 |

Essa tabela é útil quando o resultado parece errado. Loops que não alteram a condição de parada podem não terminar; teste também limites e coleções vazias.

## 4. Funções e coleções

Uma função dá nome a uma tarefa. Ela pode receber parâmetros e devolver um resultado. Assim você escreve uma regra uma vez e a reutiliza:

    funcao dobro(numero: inteiro): inteiro
      retorne numero * 2
    fimfuncao

A entrada `numero` recebe o valor chamado pela função. Ao chamar `dobro(4)`, a função calcula `4 * 2` e devolve `8`.

Uma lista guarda uma sequência de valores. Um dicionário relaciona uma chave a um valor, como o nome e o preço de um produto:

    precos <- [12.50, 8.00, 4.50]
    produto["nome"] <- "caderno"
    produto["preco"] <- 12.50

Separe uma função quando ela tiver um propósito claro, como validar uma entrada ou calcular um total. Uma função pequena facilita conferir se a regra está certa antes de usá-la em outras partes.

## 5. Da ideia a um teste

Vamos transformar uma regra conhecida em algo que você possa verificar: converter Celsius para Fahrenheit. A fórmula é `F = C × 9 / 5 + 32`. Antes de escrever o código, calcule alguns casos à mão.

| Entrada | Cálculo | Saída esperada |
|---|---|---|
| 0 °C | `0 × 9 / 5 + 32` | 32 °F |
| 100 °C | `100 × 9 / 5 + 32` | 212 °F |
| −40 °C | `−40 × 9 / 5 + 32` | −40 °F |

Agora descreva o algoritmo em três passos:

1. Leia o valor em Celsius.
2. Aplique a fórmula.
3. Mostre o valor em Fahrenheit.

Em Portugol:

    leia celsius
    fahrenheit <- celsius * 9 / 5 + 32
    escreva(fahrenheit)

Em Python:

    def celsius_para_fahrenheit(celsius: float) -> float:
        return celsius * 9 / 5 + 32

    print(celsius_para_fahrenheit(0))  # 32.0

Em Java:

    static double celsiusParaFahrenheit(double celsius) {
        return celsius * 9.0 / 5.0 + 32.0;
    }

As três soluções seguem a mesma ordem: recebem a temperatura, calculam e devolvem o resultado. O uso de `9.0` em Java deixa explícito que queremos uma divisão real. As linguagens escrevem a regra de formas diferentes, mas os casos de teste continuam os mesmos.

## Prática guiada

1. Escreva em Portugol um algoritmo que receba três notas e calcule a média.
2. Adicione uma condição: se a média for maior ou igual a 7, exiba “meta atingida”; caso contrário, “revisar”.
3. Converta cada valor da lista 18, 22, 31 para Fahrenheit usando uma repetição.
4. Antes de consultar o gabarito, calcule a saída esperada para um valor negativo e para um valor-limite.

### Respostas comentadas

1. Inicialize `soma` com zero, leia as três notas, some-as e divida por 3. A soma precisa acontecer antes da divisão; experimente 3, 6 e 9 para conferir que a média é 6.
2. Compare `media >= 7`. O símbolo inclui a nota 7. A condição representa uma regra definida para o exercício; não mede, por si só, domínio de todo o assunto.
3. Para cada `c` da lista, calcule `c * 9 / 5 + 32`. Os resultados são 64,4 °F; 71,6 °F; 87,8 °F. A repetição aplica a mesma fórmula uma vez por valor.
4. A conversão matemática aceita negativos: `−40 °C` retorna `−40 °F`. Se o domínio do problema proibir valores negativos, acrescente uma validação antes da conversão e explique essa regra.

## Mini projeto

Crie uma calculadora de orçamento. Ela recebe o preço de três itens e um percentual de desconto; exibe subtotal, desconto em reais e total.

Comece escrevendo as entradas, as operações e as saídas. Depois teste com desconto zero, desconto de 10% e preço igual a zero. Inclua uma entrada inválida e documente o que decidiu fazer com ela. Faça uma versão em Portugol e outra em Python ou Java.

## Fontes

- [Programa público da EBAC — pensamento computacional e Portugol](https://ebaconline.com.br/it-start)
- [Manual comunitário do Portugol Studio](https://diegopn.github.io/potoo-site/manual/portugol/)
- [Tutorial oficial Python — controle de fluxo e funções](https://docs.python.org/3/tutorial/controlflow.html)
- [Dev.java — primeiros passos](https://dev.java/learn/)

## Próxima etapa

Use a mesma sequência — entender a tarefa, descrever as regras e verificar um exemplo — nas atividades de [[02 - Fase 1 - Exploração das áreas de TI]].

---
