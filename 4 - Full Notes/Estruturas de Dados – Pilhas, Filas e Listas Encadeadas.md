
data: 29.11.2026
horário: 08:48
Tags: [[Estudo]], [[Programação]]

---

Essas três estruturas são **formas diferentes de organizar dados na memória do computador**, cada uma com suas próprias regras para colocar e tirar informações.

---

## 1. Pilha (*Stack*)
Pense em uma **pilha de pratos**. Você só consegue colocar um prato novo no topo e, quando precisa pegar um, tira o que está em cima.

* **Regra principal (LIFO):** *Last In, First Out* (o último a entrar é o primeiro a sair).
* **Inserção (*Push*):** O novo dado é colocado sempre no **topo** da pilha.
* **Remoção (*Pop*):** Você remove sempre o dado que está no **topo**. Nunca se tira algo do meio ou do fundo diretamente.
* **Exemplo prático:** O botão "Desfazer" (`Ctrl + Z`) ou o histórico de voltar páginas do navegador.

---

## 2. Fila (*Queue*)
Funciona exatamente como uma **fila de banco ou de supermercado**. Quem chega primeiro é atendido primeiro.

* **Regra principal (FIFO):** *First In, First Out* (o primeiro a entrar é o primeiro a sair).
* **Inserção (*Enqueue*):** O novo dado entra sempre no **final** da fila.
* **Remoção (*Dequeue*):** O dado que sai é sempre o que está no **início** (na frente) da fila.
* **Exemplo prático:** Fila de documentos esperando para serem impressos ou atendimento em suporte técnico.

---

## 3. Lista Encadeada (*Linked List*)
Imagine uma **caça ao tesouro**: cada pista guarda uma informação e aponta onde está a próxima pista. Na memória, cada item (chamado de **nó**) guarda o valor e o endereço do próximo item.

* **Regra principal:** Os dados não precisam ficar lado a lado na memória; eles são ligados por referências (ponteiros).
* **Inserção:** Pode acontecer no início, no meio ou no fim. Para inserir no meio, basta criar o novo nó, fazê-lo apontar para o próximo item e ajustar o item anterior para apontar para esse novo nó.
* **Remoção:** Também pode ser feita em qualquer posição. Basta fazer o nó anterior "pular" o item removido e apontar direto para o seguinte.
* **Exemplo prático:** Uma *playlist* de músicas onde você pode adicionar, remover ou pular faixas em qualquer ordem facilmente.

---

## Resumo Comparativo

| Estrutura | Onde insere? | Onde remove? | Analogia |
| :--- | :--- | :--- | :--- |
| **Pilha** | No topo | No topo | Pilha de pratos |
| **Fila** | No fim | No início | Fila do caixa |
| **Lista Encadeada** | Em qualquer lugar | Em qualquer lugar | Corrente de elos |
