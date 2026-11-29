
data: 29.11.2026
horário: 08:10
Tags: [[Estudo]], [[Programação]]

---

A **Notação Big O** mede o quão rápido o tempo de execução (ou uso de memória) de um algoritmo cresce conforme a quantidade de dados (`n`) aumenta. Em vez de medir em segundos, ela mede o **número de operações** no pior cenário possível.

---

### As principais complexidades (da mais rápida para a mais lenta)

| Notação | Nome | Como funciona na prática | Exemplo comum |
| :--- | :--- | :--- | :--- |
| **O(1)** | **Constante** | O tempo é sempre o mesmo, não importa o tamanho da entrada. | Acessar um item de um array pelo índice (`lista[0]`). |
| **O(log n)** | **Logarítmica** | O problema é cortado pela metade a cada passo. Muito rápido. | **Busca Binária** (procurar uma palavra num dicionário). |
| **O(n)** | **Linear** | O tempo cresce na mesma proporção dos dados. Se dobrar os dados, dobra o tempo. | Percorrer uma lista inteira com um laço `for` simples. |
| **O(n log n)** | **Linearítmica** | Divide os dados para processar e depois junta tudo. | Algoritmos de ordenação eficientes (**Merge Sort**, **Quick Sort**). |
| **O(n²)** | **Quadrática** | Para cada item, ele percorre todos os outros itens novamente. Lento com muitos dados. | Um laço `for` dentro de outro `for` (**Bubble Sort**). |
| **O(2ⁿ)** | **Exponencial** | O trabalho dobra a cada novo item adicionado. Inviável rapidamente. | Calcular Fibonacci recursivo sem otimização. |
| **O(n!)** | **Fatorial** | Testa absolutamente todas as combinações possíveis. Extremamente lento. | Problema do Caixeiro Viajante por força bruta. |

---

### Resumo visual para memorizar

Imagine que você tem uma lista de **100 itens** (`n = 100`):

* **O(1):** Faz **1** operação.
* **O(log n):** Faz cerca de **7** operações.
* **O(n):** Faz **100** operações.
* **O(n log n):** Faz cerca de **700** operações.
* **O(n²):** Faz **10.000** operações.
* **O(2ⁿ):** Faz um número com **30 zeros** de operações (o computador trava).

---

### 3 regras de ouro para calcular o Big O

1. **Ignore constantes:** Um código que faz `2n` operações continua sendo apenas **O(n)**.
2. **Considere o pior caso:** Se você busca um nome na lista e ele pode estar na última posição, a complexidade é **O(n)**.
3. **Fique apenas com o termo dominante:** Se um algoritmo tem partes **O(n²)** e partes **O(n)**, o resultado final é **O(n²)**, pois é o que mais pesa quando os dados crescem.
