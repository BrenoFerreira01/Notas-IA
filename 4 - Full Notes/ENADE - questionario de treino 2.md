data: 29.11.2026
Horário: 01:57
Tags: [[Estudo]], [[ENADE]], [[Programação]]

---

# ENADE - questionário de treino 2

Segundo simulado no estilo do ENADE, elaborado com base em **ENADE - assuntos mais cobrados** e no desempenho observado no primeiro questionário. Mantém o mesmo formato: **23 questões objetivas** (5 de Formação Geral e 18 de Componente Específico de Computação) e **3 discursivas**.

O foco de reforço está em algoritmos e estruturas de dados, complexidade, redes, sistemas operacionais, lógica e teoria da computação. Também há questões de banco de dados, engenharia de software, grafos, IA e segurança.

Como usar: marque a alternativa trocando `- [ ]` por `[x]`. Faça primeiro sem consultar o gabarito. Tempo sugerido: até 2h30.

---

## Parte I: Formação Geral

### Questão 1

> Uma universidade pública implantou um sistema de reconhecimento facial para controlar o acesso aos seus prédios. Após a implantação, estudantes negros passaram a relatar um número maior de falhas de identificação do que estudantes brancos. A instituição decidiu avaliar o sistema antes de ampliar seu uso.

Considerando ética, diversidade e uso de tecnologias, avalie as afirmações a seguir.

I. Diferenças de desempenho entre grupos podem indicar vieses nos dados de treinamento ou no desenvolvimento do sistema.
II. A auditoria dos resultados, com dados desagregados por grupos, pode ajudar a identificar desigualdades.
III. Por ser uma tecnologia automatizada, o sistema é necessariamente neutro e dispensa avaliação de impacto social.

É correto o que se afirma em

- [ ] a) I, apenas.
- [ ] b) II e III, apenas.
- [ ] c) I e II, apenas.
- [ ] d) I e III, apenas.
- [ ] e) I, II e III.

### Questão 2

> Um município implantou coleta seletiva em todos os bairros. No primeiro ano, a quantidade de resíduos encaminhados à reciclagem passou de 120 toneladas para 150 toneladas por mês. No mesmo período, a geração total de resíduos permaneceu em 600 toneladas mensais.

Com base nos dados, assinale a alternativa correta.

- [ ] a) A participação dos resíduos reciclados passou de 20% para 25%, aumento de 5 pontos percentuais.
- [ ] b) A participação dos resíduos reciclados aumentou 30 pontos percentuais.
- [ ] c) A quantidade reciclada cresceu 5% em relação ao valor inicial.
- [ ] d) A geração total de resíduos caiu 25%.
- [ ] e) A participação dos resíduos reciclados permaneceu em 20%.

### Questão 3

> Em determinada região, a expansão do acesso à internet foi acompanhada pelo aumento de serviços públicos oferecidos exclusivamente por meios digitais. Entretanto, parte da população idosa e de baixa renda relata dificuldades para utilizar esses serviços.

A resposta de política pública mais adequada para enfrentar esse problema é

- [ ] a) substituir todos os atendimentos presenciais por aplicativos, para acelerar a digitalização.
- [ ] b) restringir os serviços digitais a pessoas que comprovem possuir equipamentos recentes.
- [ ] c) suspender a oferta de serviços digitais até que toda a população tenha acesso à internet.
- [ ] d) combinar ampliação da conectividade, acessibilidade dos sistemas e apoio para alfabetização digital, mantendo canais alternativos de atendimento.
- [ ] e) transferir integralmente aos usuários a responsabilidade por aprender a utilizar as plataformas.

### Questão 4

> O trabalho por plataformas digitais pode oferecer flexibilidade de horários, mas também pode transferir aos trabalhadores custos e riscos relacionados à atividade, como manutenção de equipamentos, períodos sem demanda e ausência de proteção social.

Avalie as afirmações a seguir.

I. A flexibilidade de horários pode coexistir com instabilidade de renda.
II. A análise das condições de trabalho deve considerar tanto a autonomia anunciada quanto a distribuição efetiva de custos e riscos.
III. A intermediação por aplicativo garante, por si só, vínculo empregatício e todos os direitos trabalhistas.

É correto o que se afirma em

- [ ] a) I, apenas.
- [ ] b) I e II, apenas.
- [ ] c) II e III, apenas.
- [ ] d) I e III, apenas.
- [ ] e) I, II e III.

### Questão 5

> Uma organização pretende publicar uma base de dados sobre a utilização de seus serviços de saúde para apoiar pesquisas. A base contém informações que podem identificar diretamente os pacientes.

Para reduzir riscos à privacidade, a organização deve

- [ ] a) publicar os dados completos, desde que retire apenas o nome dos pacientes.
- [ ] b) disponibilizar a base sem controle de acesso, pois pesquisas científicas são sempre de interesse público.
- [ ] c) substituir os nomes por números, mantendo CPF, endereço e telefone para facilitar cruzamentos.
- [ ] d) publicar os dados e solicitar que os pesquisadores evitem tentar identificar os titulares.
- [ ] e) avaliar a finalidade e a base legal, minimizar os dados e aplicar técnicas adequadas de anonimização ou controles de acesso, conforme o caso.

---

## Parte II: Componente Específico (Computação)

### Questão 6

Considere o algoritmo a seguir, em pseudocódigo.

```text
para i de 1 até n faça
    j ← 1
    enquanto j <= n faça
        j ← j * 2
    fim enquanto
fim para
```

A complexidade de tempo do algoritmo, em função de `n`, é

- [ ] a) O(log n).
- [ ] b) O(n).
- [ ] c) O(n²).
- [ ] d) O(n log n).
- [ ] e) O(2ⁿ).

### Questão 7

Uma fila inicialmente vazia utiliza a política FIFO (primeiro a entrar, primeiro a sair). São executadas as operações:

`enfileira(4), enfileira(7), desenfileira(), enfileira(2), enfileira(9), desenfileira(), enfileira(5)`

Ao final, considerando a ordem da frente para o fim da fila, os elementos são

- [ ] a) 4, 7, 2, 9, 5.
- [ ] b) 2, 9, 5.
- [ ] c) 7, 2, 9, 5.
- [ ] d) 9, 2, 5.
- [ ] e) 7, 9, 5.

### Questão 8

As chaves `40, 20, 60, 10, 30, 50, 70, 25` são inseridas, nessa ordem, em uma árvore binária de busca inicialmente vazia, sem balanceamento.

O percurso em **pré-ordem** dessa árvore é

- [ ] a) 10, 20, 25, 30, 40, 50, 60, 70.
- [ ] b) 40, 20, 10, 30, 25, 60, 50, 70.
- [ ] c) 10, 25, 30, 20, 50, 70, 60, 40.
- [ ] d) 40, 20, 60, 10, 30, 50, 70, 25.
- [ ] e) 25, 30, 10, 20, 50, 70, 60, 40.

### Questão 9

> Uma plataforma de entregas representa seus pontos de distribuição por vértices e as rotas por arestas ponderadas, cujos pesos representam distâncias não negativas.

Sobre algoritmos de grafos, avalie as afirmações a seguir.

I. O algoritmo de Dijkstra pode ser utilizado para encontrar caminhos mínimos quando todos os pesos das arestas são não negativos.
II. A busca em profundidade (DFS) sempre encontra, em qualquer grafo não ponderado, o caminho com o menor número de arestas.
III. A busca em largura (BFS) encontra caminhos com o menor número de arestas em grafos não ponderados, quando parte de um vértice de origem.

É correto o que se afirma em

- [ ] a) I, apenas.
- [ ] b) II, apenas.
- [ ] c) I e II, apenas.
- [ ] d) I e III, apenas.
- [ ] e) I, II e III.

### Questão 10

Uma aplicação precisa ordenar uma lista de 200 mil registros. A equipe considera o Quick Sort e o Merge Sort.

Avalie as afirmações a seguir.

I. O Quick Sort possui complexidade média O(n log n), mas pode apresentar O(n²) no pior caso em implementações usuais.
II. O Merge Sort clássico possui complexidade O(n log n) no pior caso e requer memória auxiliar proporcional a n para vetores.
III. O Quick Sort clássico, em qualquer implementação e escolha de pivô, garante O(n log n) no pior caso.

É correto o que se afirma em

- [ ] a) I, apenas.
- [ ] b) II e III, apenas.
- [ ] c) I e II, apenas.
- [ ] d) I e III, apenas.
- [ ] e) I, II e III.

### Questão 11

Considere as tabelas a seguir.

**Departamento**

| id | nome |
|---|---|
| 1 | TI |
| 2 | Financeiro |
| 3 | RH |

**Funcionario**

| id | nome | departamento_id | salario |
|---|---|---|---:|
| 10 | Ana | 1 | 5000 |
| 11 | Beto | 1 | 4000 |
| 12 | Caio | 2 | 4500 |
| 13 | Dora | 2 | 6000 |
| 14 | Eva | 3 | 3500 |

Considere a consulta:

```sql
SELECT d.nome, COUNT(*) AS total
FROM Departamento d
JOIN Funcionario f ON f.departamento_id = d.id
WHERE f.salario >= 4500
GROUP BY d.nome
HAVING COUNT(*) >= 2;
```

Qual é o resultado da consulta?

- [ ] a) TI: 2 e Financeiro: 2.
- [ ] b) TI: 1 e Financeiro: 2.
- [ ] c) Financeiro: 2 e RH: 1.
- [ ] d) TI: 2, Financeiro: 2 e RH: 1.
- [ ] e) nenhuma linha.

### Questão 12

Considere a relação `Inscricao(aluno_id, curso_id, nome_aluno, nome_curso, data_inscricao, nota)`, cuja chave primária é `(aluno_id, curso_id)`, e as dependências funcionais:

- `aluno_id → nome_aluno`
- `curso_id → nome_curso`
- `(aluno_id, curso_id) → data_inscricao, nota`

A decomposição mais adequada para eliminar dependências parciais e aproximar a relação da 2FN é

- [ ] a) manter todos os atributos em uma única tabela, pois a chave é composta.
- [ ] b) criar `Aluno(aluno_id, nome_aluno)`, `Curso(curso_id, nome_curso)` e `Inscricao(aluno_id, curso_id, data_inscricao, nota)`.
- [ ] c) remover `aluno_id` e `curso_id`, mantendo apenas os nomes.
- [ ] d) criar uma tabela separada apenas para `nota`, sem chave estrangeira.
- [ ] e) dividir a relação em duas tabelas, uma para atributos numéricos e outra para atributos textuais, sem preservar relacionamentos.

### Questão 13

> Em um sistema de reservas, uma transação T1 consulta a quantidade de vagas disponíveis para um evento. Antes de T1 terminar, outra transação T2 insere uma nova reserva que satisfaz o mesmo filtro da consulta. Quando T1 repete a consulta, uma linha adicional aparece.

A anomalia descrita é denominada

- [ ] a) atualização perdida.
- [ ] b) leitura suja.
- [ ] c) leitura não repetível.
- [ ] d) leitura fantasma.
- [ ] e) impasse (*deadlock*).

### Questão 14

> Uma equipe de desenvolvimento está levantando requisitos para um sistema de biblioteca. O sistema deverá permitir empréstimos e devoluções, além de responder às consultas em até dois segundos em 95% das solicitações.

Avalie as afirmações a seguir.

I. “Permitir registrar empréstimos e devoluções” descreve um requisito funcional.
II. “Responder em até dois segundos em 95% das solicitações” descreve um requisito não funcional de desempenho.
III. Um diagrama de casos de uso pode representar atores e funcionalidades oferecidas pelo sistema.
IV. Requisitos não funcionais são dispensáveis quando os requisitos funcionais estão completos.

É correto o que se afirma em

- [ ] a) I e IV, apenas.
- [ ] b) II e IV, apenas.
- [ ] c) I, II e III, apenas.
- [ ] d) I, III e IV, apenas.
- [ ] e) I, II, III e IV.

### Questão 15

> Um sistema de notificações deve permitir que diferentes módulos sejam avisados quando o estado de um pedido mudar. A equipe deseja evitar que o módulo de pedidos conheça diretamente todos os módulos interessados.

O padrão de projeto mais adequado é o

- [ ] a) Singleton.
- [ ] b) Observer.
- [ ] c) Adapter.
- [ ] d) Factory Method.
- [ ] e) Composite.

### Questão 16

Um sistema aceita notas entre 0 e 10, inclusive. A equipe de testes aplicará análise de valor-limite, considerando os valores imediatamente abaixo, nos limites e imediatamente acima.

Qual conjunto de testes é mais adequado?

- [ ] a) 0, 5 e 10.
- [ ] b) 1, 4, 6 e 9.
- [ ] c) -1, 0, 1, 9, 10 e 11.
- [ ] d) -10, 5 e 20.
- [ ] e) 2, 3, 7 e 8.

### Questão 17

Uma rede local utiliza a faixa `10.0.8.0/27`.

Considerando IPv4 e a convenção usual de reservar o endereço da rede e o endereço de broadcast, a quantidade de endereços utilizáveis por hosts e a máscara correspondente são, respectivamente,

- [ ] a) 32 e 255.255.255.224.
- [ ] b) 30 e 255.255.255.224.
- [ ] c) 30 e 255.255.255.192.
- [ ] d) 62 e 255.255.255.224.
- [ ] e) 28 e 255.255.255.240.

### Questão 18

Avalie as asserções a seguir e a relação proposta entre elas.

I. Uma aplicação de transferência de arquivos normalmente utiliza TCP quando precisa garantir entrega confiável e ordenada dos dados.

PORQUE

II. O TCP oferece mecanismos de confirmação, retransmissão e controle de fluxo, contribuindo para a entrega confiável dos bytes transmitidos.

A respeito dessas asserções, assinale a opção correta.

- [ ] a) As asserções I e II são proposições verdadeiras, e a II é uma justificativa correta da I.
- [ ] b) As asserções I e II são proposições verdadeiras, mas a II não é uma justificativa correta da I.
- [ ] c) A asserção I é uma proposição verdadeira, e a II é uma proposição falsa.
- [ ] d) A asserção I é uma proposição falsa, e a II é uma proposição verdadeira.
- [ ] e) As asserções I e II são proposições falsas.

### Questão 19

Em um sistema operacional, três processos disputam recursos. Cada processo pode manter um recurso enquanto solicita outro, e os recursos não podem ser retirados à força dos processos.

Sobre deadlocks, avalie as afirmações a seguir.

I. A espera circular é uma das condições necessárias para a ocorrência de deadlock.
II. A prevenção de deadlock pode ser feita impedindo que pelo menos uma das condições necessárias ocorra.
III. A ocorrência de deadlock é sempre resolvida automaticamente pelo escalonador de CPU, sem intervenção do sistema operacional.

É correto o que se afirma em

- [ ] a) I, apenas.
- [ ] b) II, apenas.
- [ ] c) I e II, apenas.
- [ ] d) I e III, apenas.
- [ ] e) I, II e III.

### Questão 20

Considere a proposição: “O servidor responde e o banco de dados está disponível”.

Sejam `p`: “O servidor responde” e `q`: “O banco de dados está disponível”.

A negação lógica dessa proposição é

- [ ] a) `¬p ∧ ¬q`.
- [ ] b) `p ∧ ¬q`.
- [ ] c) `¬p ∨ ¬q`.
- [ ] d) `p ∨ q`.
- [ ] e) `¬p ∧ q`.

### Questão 21

Considere a linguagem `L = { w ∈ {0,1}* | w termina com 01 }`.

Avalie as afirmações a seguir.

I. A linguagem L é regular.
II. Existe um autômato finito determinístico que reconhece L.
III. Toda linguagem regular pode ser reconhecida por algum autômato finito não determinístico.
IV. A linguagem L exige memória ilimitada para contar a quantidade de símbolos antes do sufixo `01`.

É correto o que se afirma em

- [ ] a) I e IV, apenas.
- [ ] b) II e IV, apenas.
- [ ] c) I, II e III, apenas.
- [ ] d) I, III e IV, apenas.
- [ ] e) I, II, III e IV.

### Questão 22

> Uma equipe avalia um classificador de doenças raras. Em uma base com 10.000 pessoas, apenas 100 possuem a doença. O modelo classifica todos os casos como “sem doença” e obtém 99% de acurácia.

Nesse cenário, a interpretação mais adequada é

- [ ] a) o modelo é excelente, pois acurácia de 99% demonstra alta capacidade de detectar a doença.
- [ ] b) o modelo tem necessariamente alta sensibilidade, pois erra apenas 1% dos exemplos.
- [ ] c) a acurácia isolada é insuficiente; é necessário observar métricas como sensibilidade, precisão e matriz de confusão.
- [ ] d) a base deve ser descartada, pois conjuntos desbalanceados não podem ser usados em aprendizado supervisionado.
- [ ] e) o problema deve ser resolvido exclusivamente aumentando o número de épocas de treinamento.

### Questão 23

> Um site recebe dados de usuários por meio de formulários. Uma pessoa mal-intencionada insere no campo de busca um trecho de código que, quando exibido sem tratamento na página, é executado no navegador de outros usuários.

O tipo de ataque descrito é

- [ ] a) *SQL injection*.
- [ ] b) *cross-site scripting* (XSS).
- [ ] c) negação de serviço distribuída (DDoS).
- [ ] d) força bruta.
- [ ] e) *spoofing* de DNS.

---

## Parte III: Questões discursivas

### Discursiva 1 (Formação Geral)

> Sistemas automatizados são utilizados em processos seletivos, concessão de crédito, segurança pública e oferta de serviços. Embora possam aumentar a eficiência, decisões automatizadas podem reproduzir desigualdades presentes nos dados e nos processos sociais.

Redija um texto dissertativo sobre os desafios éticos do uso de sistemas automatizados na sociedade, abordando:

a) um benefício social ou econômico proporcionado por esses sistemas;

b) dois riscos relacionados a vieses, discriminação, privacidade ou falta de transparência;

c) uma medida de governança ou política pública que contribua para o uso responsável dessas tecnologias.

*(Até 15 linhas)*

### Discursiva 2 (Componente Específico)

> Um sistema recebe uma lista de identificadores de usuários e precisa determinar se existe algum valor duplicado. A implementação atual compara cada elemento com todos os demais, repetindo comparações.

Responda aos itens:

a) apresente a complexidade de tempo da solução atual e justifique;

b) descreva, em pseudocódigo, uma solução baseada em tabela hash ou conjunto;

c) informe as complexidades esperadas de tempo e espaço da solução proposta e explique o compromisso entre elas.

### Discursiva 3 (Componente Específico)

> Uma instituição pretende interligar três unidades por uma rede IP. Cada unidade possui computadores, impressoras e servidores. A instituição também precisa proteger os dados transmitidos e manter os serviços disponíveis.

Elabore uma proposta técnica que contemple:

a) a divisão de uma rede `192.168.20.0/24` em pelo menos quatro sub-redes de mesmo tamanho, indicando o prefixo e a quantidade de endereços utilizáveis por sub-rede;

b) duas medidas de segurança para proteger a comunicação e os equipamentos da rede, justificando sua escolha;

c) uma estratégia de disponibilidade ou continuidade do serviço em caso de falha de um equipamento ou enlace.

---

## Gabarito comentado

> [!success]- Gabarito das objetivas (clique para abrir)
>
> | Questão | Resposta | Comentário |
> |---|---|---|
> | 1 | **c** | I e II são verdadeiras. Sistemas automatizados podem reproduzir vieses dos dados ou do projeto; automação não garante neutralidade. |
> | 2 | **a** | 120/600 = 20% e 150/600 = 25%. A variação é de 5 pontos percentuais. Em quantidade, o aumento foi de 30 toneladas, ou 25% sobre 120. |
> | 3 | **d** | Inclusão digital exige conectividade, acessibilidade, capacitação e alternativas de atendimento para não excluir grupos vulneráveis. |
> | 4 | **b** | I e II são verdadeiras. A existência de uma plataforma não garante vínculo empregatício nem direitos automaticamente. |
> | 5 | **e** | A proteção depende de finalidade, base legal, minimização e medidas proporcionais. Retirar apenas o nome não garante anonimização. |
> | 6 | **d** | O laço externo executa n vezes. O interno dobra j a cada iteração, executando O(log n) vezes. Total: O(n log n). |
> | 7 | **c** | A fila evolui: [4,7] → sai 4 → [7,2,9] → sai 7 → [2,9] → entra 5. Resultado: [2,9,5]. |
> | 8 | **b** | Pré-ordem visita raiz, esquerda e direita. A raiz é 40; a subárvore esquerda é 20, 10, 30, 25; a direita é 60, 50, 70. |
> | 9 | **d** | Dijkstra é adequado com pesos não negativos. DFS não garante o menor caminho em número de arestas; BFS garante em grafos não ponderados. |
> | 10 | **c** | I e II são verdadeiras. III é falsa porque o Quick Sort pode ter pior caso O(n²), dependendo da partição e da escolha do pivô. |
> | 11 | **a** | Após o WHERE, TI tem Ana e Beto (2); Financeiro tem Caio e Dora (2); RH não tem funcionário com salário ≥ 4500. Ambos passam no HAVING. |
> | 12 | **b** | `nome_aluno` depende apenas de `aluno_id`, e `nome_curso` apenas de `curso_id`, partes da chave composta. Separar as entidades remove essas dependências parciais. |
> | 13 | **d** | A repetição da consulta retorna uma linha nova inserida por outra transação: leitura fantasma (*phantom read*). |
> | 14 | **c** | I, II e III são verdadeiras. Requisitos não funcionais definem atributos de qualidade e restrições importantes; não são dispensáveis. |
> | 15 | **b** | Observer permite que um objeto notifique vários observadores sobre mudanças, reduzindo o acoplamento entre emissor e interessados. |
> | 16 | **c** | Os valores imediatamente externos e os limites são -1, 0, 1, 9, 10 e 11. |
> | 17 | **b** | `/27` deixa 5 bits para hosts: 2⁵ = 32 endereços, dos quais 30 são utilizáveis. Máscara: 255.255.255.224. |
> | 18 | **a** | As duas asserções são verdadeiras, e os mecanismos descritos na II justificam o uso do TCP quando confiabilidade e ordenação são necessárias. |
> | 19 | **c** | I e II são verdadeiras. Deadlock não é resolvido automaticamente pelo escalonador; o sistema pode precisar detectar e recuperar-se do impasse. |
> | 20 | **c** | Pela lei de De Morgan, `¬(p ∧ q) ≡ ¬p ∨ ¬q`. Basta que uma das duas proposições seja falsa para negar a conjunção. |
> | 21 | **c** | L é regular, portanto pode ser reconhecida por AFD e AFN. Não exige memória ilimitada: basta acompanhar os últimos símbolos relevantes. |
> | 22 | **c** | Como apenas 1% dos exemplos é positivo, classificar todos como negativos já produz 99% de acurácia, mas sensibilidade zero para a classe positiva. |
> | 23 | **b** | XSS ocorre quando conteúdo malicioso é injetado e executado no navegador de outros usuários. SQL injection explora consultas ao banco de dados. |
>
> [!example]- Padrão de resposta das discursivas (clique para abrir)
>
> **Discursiva 1.** (a) Benefícios possíveis: rapidez na análise de grandes volumes de dados, padronização de procedimentos, apoio à decisão e ampliação do acesso a serviços. (b) Riscos: dados históricos discriminatórios podem gerar decisões enviesadas; coleta excessiva pode violar privacidade; modelos opacos dificultam contestação e responsabilização. (c) Medidas: auditorias periódicas de impacto e viés, transparência sobre critérios, supervisão humana, canais de contestação, proteção de dados e regras claras de responsabilização. A resposta deve contemplar os três itens.
>
> **Discursiva 2.** (a) O(n²), pois cada elemento pode ser comparado com os demais; o número de pares é aproximadamente n(n−1)/2. (b) Exemplo:
>
> ```text
> funcao possuiDuplicado(lista):
>     vistos ← conjunto vazio
>     para cada elemento x em lista faça
>         se x pertence a vistos então
>             retorne VERDADEIRO
>         adicione x a vistos
>     retorne FALSO
> ```
>
> (c) Tempo esperado O(n), considerando operações de tabela hash em tempo médio O(1), e espaço O(n), pois o conjunto pode armazenar até n elementos. A solução utiliza memória adicional para reduzir o tempo de busca.
>
> **Discursiva 3.** (a) Uma divisão possível é usar quatro sub-redes `/26`, cada uma com 64 endereços totais e 62 utilizáveis. Exemplos: `192.168.20.0/26`, `192.168.20.64/26`, `192.168.20.128/26` e `192.168.20.192/26`. (b) Medidas possíveis: WPA3 ou autenticação forte em redes sem fio; TLS ou VPN para proteger dados em trânsito; firewall com regras restritivas; segmentação por VLAN; atualização e correção de sistemas; controle de acesso e autenticação multifator. A resposta deve justificar duas medidas. (c) Exemplos: enlaces redundantes, equipamentos de rede redundantes, nobreak, backups, monitoramento e plano de recuperação. Deve explicar como a medida reduz o impacto de uma falha.
