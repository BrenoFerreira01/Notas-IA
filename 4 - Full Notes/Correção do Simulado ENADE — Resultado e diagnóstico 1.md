
data: 29.11.2026
horário: 09:38
<<<<<<< HEAD
Tags: [[Estudo]], [[ENADE]], [[Programação]]

---

**Base:** arquivo “ENADE - questionário de treino.md”, enviado pelo estudante. 

=======
Tags: 

---

**Base:** arquivo “ENADE - questionário de treino.md”, enviado pelo estudante.  
>>>>>>> origin/main
**Escopo:** 23 questões objetivas. As 3 discursivas estavam sem respostas preenchidas e, por isso, não receberam nota.

> **Nota metodológica:** a nota abaixo é uma conversão proporcional do desempenho nas questões objetivas. Não é uma nota oficial do ENADE, cuja metodologia de cálculo é própria.

## 1. Resultado geral

- **Acertos:** 10 de 23
- **Erros:** 13 de 23
- **Aproveitamento:** 43,48%
- **Nota proporcional:** 4,35/10,00

### Resultado por componente

| Componente | Acertos | Total | Aproveitamento |
|---|---:|---:|---:|
| Formação Geral | 3 | 5 | 60,00% |
| Componente Específico de Computação | 7 | 18 | 38,89% |
| **Total** | **10** | **23** | **43,48%** |

## 2. Correção questão por questão

### Parte I — Formação Geral

#### Questão 1 — Fake news e liberdade de expressão
**Resultado: errada.** Sua resposta: **A**. Gabarito: **C**.

- I — Verdadeira. Algoritmos que priorizam engajamento podem ampliar conteúdos sensacionalistas, inclusive falsos.
- II — Verdadeira. Educação midiática ajuda cidadãos a verificar fontes antes de compartilhar informações.
- III — Falsa. Remover todo conteúdo controverso sem critérios transparentes não é a medida que melhor preserva a liberdade de expressão.

A resposta correta é **I e II, apenas**. Você marcou somente I e deixou de considerar a afirmação II.

**Revisar:** interpretação de enunciados com múltiplas afirmações e avaliação individual de cada item.

#### Questão 2 — Lixo eletrônico
**Resultado: correta.** Sua resposta: **A**. Gabarito: **A**.

As duas asserções são verdadeiras, e a II justifica a I: equipamentos eletrônicos podem conter metais pesados, como chumbo, cádmio e mercúrio, capazes de contaminar solo e água e representar riscos ambientais e à saúde.

**Ponto forte:** compreensão de relações de causa e consequência.

#### Questão 3 — Interpretação de dados e porcentagem
**Resultado: errada.** Sua resposta: **A**. Gabarito: **B**.

Variações em pontos percentuais:

- Região A: 84% − 70% = **14 pontos percentuais**.
- Região B: 77% − 55% = **22 pontos percentuais**.
- Região C: 88% − 80% = **8 pontos percentuais**.

O crescimento relativo da região B foi:

<<<<<<< HEAD
\[\frac{77-55}{55}\times 100 = 40\%\]
=======
\[
\frac{77-55}{55}\times 100 = 40\%
\]
>>>>>>> origin/main

Logo, a alternativa correta é **B**. A região B teve crescimento relativo de 40%. A região B também teve o maior aumento em pontos percentuais.

**Revisar:** porcentagem, regra de três, crescimento relativo, pontos percentuais e leitura de tabelas e gráficos.

#### Questão 4 — Uberização do trabalho
**Resultado: correta.** Sua resposta: **D**. Gabarito: **D**.

- I — Verdadeira. Flexibilidade de horários costuma ser apontada como vantagem.
- II — Verdadeira. A ausência de vínculo formal pode reduzir o acesso a direitos trabalhistas.
- III — Falsa. Não há garantia geral de renda independentemente das horas trabalhadas.

A alternativa correta é **I e II, apenas**.

#### Questão 5 — Acessibilidade digital
**Resultado: correta.** Sua resposta: **E**. Gabarito: **E**.

Textos alternativos descritivos para imagens e legendas para vídeos ampliam o acesso de pessoas com deficiência visual e auditiva. As demais alternativas apresentariam barreiras de acessibilidade.

**Ponto forte:** noções de inclusão e acessibilidade digital.

### Parte II — Componente Específico de Computação

#### Questão 6 — Complexidade de algoritmos
**Resultado: errada.** Sua resposta: **A — O(log n)**. Gabarito: **C — O(n log n)**.

O laço externo executa \(n\) vezes. Dentro dele, `j` começa em 1 e dobra a cada repetição (`j ← j * 2`), portanto o laço interno executa aproximadamente \(\log_2 n\) vezes.

Assim:

\[
O(n)\times O(\log n)=O(n\log n)
\]

Você identificou a complexidade do laço interno, mas não considerou o laço externo.

**Revisar:** análise de laços aninhados, crescimento assintótico e notações O(1), O(log n), O(n), O(n log n) e O(n²).

#### Questão 7 — Pilha
**Resultado: errada.** Sua resposta: **A**. Gabarito: **B**.

A pilha segue LIFO (*Last In, First Out*): o último elemento inserido é o primeiro a sair.

Acompanhamento:

1. `empilha(1)` → [1]
2. `empilha(2)` → [1, 2]
3. `desempilha()` → sai 2; fica [1]
4. `empilha(3)` → [1, 3]
5. `empilha(4)` → [1, 3, 4]
6. `desempilha()` → sai 4; fica [1, 3]
7. `desempilha()` → sai 3; fica [1]
8. `empilha(5)` → [1, 5]

Valores removidos: **2, 4, 3**. Topo final: **5**.

**Revisar:** pilhas, filas, listas encadeadas e operações de inserção e remoção.

#### Questão 8 — Árvore binária de busca
**Resultado: errada.** Sua resposta: **A**. Gabarito: **C**.

A árvore formada é:

```text
          50
        /    \
      30      70
     /  \    /  \
   20   40  60   80
        /
       35
```

Pós-ordem percorre **esquerda, direita, raiz**. Portanto:

**20, 35, 40, 30, 60, 80, 70, 50.**

A alternativa A corresponde ao percurso em ordem, não à pós-ordem.

**Revisar:** inserção em árvores binárias de busca e percursos pré-ordem, em ordem e pós-ordem.

#### Questão 9 — Algoritmos em grafos
**Resultado: errada.** Sua resposta: **A**. Gabarito: **D**.

- I — Falsa. Dijkstra não garante caminhos mínimos corretos quando há arestas negativas.
- II — Verdadeira. Bellman-Ford consegue detectar ciclos de peso negativo alcançáveis a partir da origem.
- III — Verdadeira. Em grafos não ponderados, BFS encontra caminhos com o menor número de arestas.

A alternativa correta é **II e III, apenas**.

**Revisar:** Dijkstra, Bellman-Ford, BFS, DFS e grafos ponderados e não ponderados.

#### Questão 10 — Merge Sort
**Resultado: correta.** Sua resposta: **C**. Gabarito: **C**.

A afirmação I é verdadeira: o Merge Sort tem complexidade de tempo O(n log n) no pior caso. A afirmação II é falsa: a implementação clássica do Merge Sort utiliza memória auxiliar proporcional à entrada, geralmente O(n), não sendo *in-place*.

#### Questão 11 — SQL, JOIN, GROUP BY e HAVING
**Resultado: errada.** Sua resposta: **A**. Gabarito: **E**.

O `WHERE a.curso = 'CC'` mantém Ana e Carla. Depois, o agrupamento é feito por aluno. O `HAVING COUNT(*) > 2` elimina Ana, pois ela tem apenas duas matrículas, e mantém Carla, que tem três.

Média de Carla:

\[
\frac{9+5+7,5}{3}=7,1666\ldots\approx 7,17
\]

Resultado: **uma linha — Carla (7,17)**.

Você incluiu Ana, embora ela não satisfaça a condição do `HAVING`.

**Revisar:** SELECT, JOIN, WHERE, GROUP BY, HAVING e funções COUNT e AVG; especialmente a diferença entre WHERE e HAVING.

#### Questão 12 — Normalização de banco de dados
**Resultado: correta.** Sua resposta: **A**. Gabarito: **A**.

A chave primária é composta por `(num_pedido, cod_produto)`. Entretanto, `num_pedido → data, cod_cliente`: esses atributos dependem apenas de parte da chave composta. Isso caracteriza dependência funcional parcial e viola a Segunda Forma Normal (2FN).

Também há dependência transitiva: `num_pedido → cod_cliente → nome_cliente`.

#### Questão 13 — Transações e propriedades ACID
**Resultado: correta.** Sua resposta: **D**. Gabarito: **D**.

Ocorreu uma atualização perdida (*lost update*): as duas transações leram o saldo inicial de R$ 100, e a gravação de T2 sobrescreveu o resultado de T1. A propriedade ACID relacionada é o isolamento (*Isolation*).

#### Questão 14 — Scrum
**Resultado: correta.** Sua resposta: **E**. Gabarito: **E**.

- I — Verdadeira. O Product Owner é responsável por maximizar o valor do produto e pelo gerenciamento eficaz do Product Backlog.
- II — Verdadeira. A Daily Scrum tem duração máxima de 15 minutos.
- III — Falsa. O Scrum Master não distribui tarefas individualmente aos desenvolvedores.
- IV — Verdadeira. O escopo pode ser esclarecido e renegociado com o Product Owner, desde que a meta da Sprint não seja comprometida.

#### Questão 15 — Padrões de projeto
**Resultado: errada.** Sua resposta: **E — Composite**. Gabarito: **A — Strategy**.

O padrão Strategy permite encapsular diferentes algoritmos por trás de uma interface comum e trocar a estratégia em tempo de execução. É adequado para diferentes formas de cálculo de frete, como PAC, Sedex e retirada.

Composite tem outra finalidade: representar estruturas hierárquicas em árvore e tratar objetos individuais e composições de maneira uniforme.

Exemplo conceitual:

```text
interface Frete:
    calcular(valor)

classe PAC implementa Frete
classe Sedex implementa Frete
classe Retirada implementa Frete
```

**Revisar:** Strategy, Singleton, Observer, Adapter e Composite.

#### Questão 16 — Testes de software
**Resultado: correta.** Sua resposta: **B**. Gabarito: **B**.

O campo aceita idades inteiras de 18 a 60, inclusive. A análise de valor-limite testa as bordas e seus vizinhos:

- 17 — inválido;
- 18 — válido;
- 60 — válido;
- 61 — inválido.

#### Questão 17 — Protocolos de transporte
**Resultado: errada.** Sua resposta: **B**. Gabarito: **A**.

As duas afirmações são verdadeiras, e a II justifica a I. Aplicações de voz e vídeo em tempo real frequentemente usam UDP porque o protocolo não oferece retransmissão de segmentos nem controle de congestionamento próprios do TCP, reduzindo a sobrecarga e podendo favorecer menor latência. Essas aplicações podem tolerar perdas ocasionais de pacotes.

**Revisar:** TCP e UDP, confiabilidade, retransmissão, controle de congestionamento e aplicações em tempo real.

#### Questão 18 — Endereçamento IPv4 e CIDR
**Resultado: errada.** Sua resposta: **A**. Gabarito: **E**.

O prefixo `/26` deixa 6 bits para endereços de host:

\[
32-26=6
\]

Total de endereços:

\[
2^6=64
\]

Dois endereços são reservados — rede e broadcast —, portanto:

\[
64-2=62
\]

A máscara é `255.255.255.192`. A alternativa correta é **62 hosts utilizáveis e máscara 255.255.255.192**.

Você identificou a máscara, mas contou os 64 endereços totais como se todos fossem utilizáveis por hosts.

**Revisar:** CIDR, máscaras, endereço de rede, broadcast e quantidade de hosts utilizáveis.

#### Questão 19 — Deadlocks
**Resultado: errada.** Sua resposta: **B**. Gabarito: **C**.

- I — Verdadeira. As quatro condições de Coffman precisam coexistir para ocorrer deadlock: exclusão mútua, posse e espera, não preempção e espera circular.
- II — Verdadeira. Uma ordem global de aquisição de recursos impede a espera circular.
- III — Falsa. O algoritmo do banqueiro é uma técnica de prevenção/evitação de deadlocks, não de detecção de um impasse já ocorrido.

A alternativa correta é **I e II, apenas**.

**Revisar:** condições de Coffman, prevenção, evitação e detecção de deadlocks e algoritmo do banqueiro.

#### Questão 20 — Lógica proposicional
**Resultado: errada.** Sua resposta: **A**. Gabarito: **B**.

Seja P = “o sistema está online” e Q = “o backup foi executado”. A proposição é \(P\rightarrow Q\).

A negação de uma implicação é:

\[
\neg(P\rightarrow Q)=P\land\neg Q
\]

Em palavras: **o sistema está online e o backup não foi executado**.

A alternativa A é a contrapositiva da proposição original, não sua negação.

**Revisar:** tabelas-verdade, conectivos, implicação, equivalência lógica, negação e leis de De Morgan.

#### Questão 21 — Teoria da computação
**Resultado: errada.** Sua resposta: **A**. Gabarito: **D**.

- I — Verdadeira. A linguagem \(L=\{a^nb^n\mid n\geq0\}\) não é regular; isso pode ser demonstrado pelo lema do bombeamento.
- II — Verdadeira. Todo AFN possui um AFD equivalente.
- III — Falsa. O problema da parada é indecidível; não existe algoritmo geral que o resolva para todos os programas e entradas.
- IV — Verdadeira. A linguagem pode ser gerada por uma gramática livre de contexto, por exemplo \(S\rightarrow aSb\mid\varepsilon\).

A alternativa correta é **I, II e IV, apenas**.

**Revisar:** linguagens regulares e livres de contexto, AFN, AFD, gramáticas, lema do bombeamento, máquina de Turing e decidibilidade.

#### Questão 22 — Aprendizado de máquina
**Resultado: correta.** Sua resposta: **D**. Gabarito: **D**.

A acurácia de 99% no treino e 62% na validação indica possível *overfitting*: o modelo se ajustou muito aos dados de treinamento, mas generalizou mal. Regularização, mais dados de treino, redução da complexidade e ajuste de hiperparâmetros podem ajudar.

#### Questão 23 — Criptografia e assinatura digital
**Resultado: correta.** Sua resposta: **A**. Gabarito: **A**.

Alice calcula o hash do contrato e gera a assinatura usando sua chave privada. Bob verifica a assinatura com a chave pública de Alice. Isso permite verificar autenticidade e integridade e apoia o não repúdio. A assinatura digital, por si só, não garante confidencialidade.

## 3. Diagnóstico por área

A tabela abaixo agrupa as questões por assunto predominante. É uma classificação didática, não uma divisão oficial de pontuação do ENADE.

| Área | Questões consideradas | Acertos | Aproveitamento |
|---|---|---:|---:|
| Formação Geral | 1–5 | 3/5 | 60% |
| Algoritmos e estruturas de dados | 6–10 | 1/5 | 20% |
| Banco de dados | 11–13 | 2/3 | 66,7% |
| Engenharia de software | 14–16 | 2/3 | 66,7% |
| Redes de computadores | 17–18 | 0/2 | 0% |
| Sistemas operacionais | 19 | 0/1 | 0% |
| Lógica e teoria da computação | 20–21 | 0/2 | 0% |
| IA e segurança da informação | 22–23 | 2/2 | 100% |

### Maiores dificuldades

1. **Algoritmos e estruturas de dados — 20%:** complexidade, pilhas, árvores, grafos e percursos.
2. **Redes de computadores — 0%:** TCP/UDP e cálculo de sub-redes IPv4.
3. **Lógica e teoria da computação — 0%:** negação de implicações, autômatos, linguagens formais e decidibilidade.
4. **Sistemas operacionais — 0%:** deadlocks e algoritmo do banqueiro.

### Pontos relativamente fortes

- **IA e segurança da informação:** acertou as duas questões.
- **Banco de dados:** acertou normalização e transações; precisa reforçar SQL.
- **Engenharia de software:** acertou Scrum e testes; precisa revisar padrões de projeto.
- **Formação Geral:** acertou três das cinco questões; vale reforçar interpretação e porcentagem.

## 4. Questões discursivas

As três questões discursivas estavam sem respostas preenchidas no arquivo. Portanto, não é possível atribuir nota a elas.

### Discursiva 1 — IA e mundo do trabalho

Uma resposta completa deveria abordar:

- Um impacto positivo, como automação de tarefas repetitivas, aumento de produtividade ou apoio à tomada de decisão.
- Um risco social, como desemprego em funções automatizáveis, concentração de renda, vieses discriminatórios ou precarização.
- Uma política pública, como requalificação profissional gratuita, regulação com transparência e auditoria ou proteção social durante a transição.

Também seriam avaliadas coesão, organização textual e norma-padrão.

### Discursiva 2 — Algoritmos e códigos repetidos

- **a)** A comparação de cada elemento com os demais tem complexidade O(n²), pois pode realizar cerca de \(n(n-1)/2\) comparações.
- **b)** Uma solução mais eficiente pode usar uma tabela hash ou conjunto:

```text
funcao temRepetido(v):
    vistos ← conjunto vazio
    para cada x em v faça
        se x ∈ vistos então retorne VERDADEIRO
        adicione x em vistos
    retorne FALSO
```

- **c)** A solução com conjunto tem tempo O(n) no caso médio e espaço O(n). Ela utiliza mais memória para reduzir o tempo de execução. Outra alternativa é ordenar e comparar elementos vizinhos, com tempo O(n log n), variando o espaço conforme o algoritmo de ordenação.

### Discursiva 3 — LGPD e segurança

- **a)** O histórico de atendimentos pode revelar dados referentes à saúde e, portanto, é dado pessoal sensível nos termos da LGPD. Nome, CPF e telefone são dados pessoais, mas não são, por si só, dados sensíveis.
- **b)** Medidas possíveis: criptografia em trânsito e em repouso; controle de acesso por perfil e autenticação multifator; logs de auditoria; minimização e pseudonimização; backups protegidos; testes contra SQL injection e XSS. É necessário justificar cada medida.
- **c)** Um direito do titular pode ser o acesso aos dados, implementado por uma funcionalidade segura para consulta ou exportação. Também podem ser abordados correção, portabilidade, eliminação quando aplicável e revogação do consentimento, respeitadas as obrigações legais de guarda.

## 5. Plano de revisão recomendado

### Prioridade 1 — estudar primeiro

- Notação Big O, laços aninhados e recursividade.
- Pilhas, filas, listas e árvores binárias.
- Grafos, BFS, DFS, Dijkstra e Bellman-Ford.
- TCP, UDP, IPv4, CIDR e subnetting.
- Proposições, implicação, negação e tabelas-verdade.
- AFN, AFD, gramáticas, linguagens regulares e livres de contexto.

### Prioridade 2 — consolidar

**Banco de dados**
- SQL intermediário, JOIN, GROUP BY e HAVING.
- Funções de agregação.
- Normalização até 3FN.
- Transações e ACID.

**Engenharia de software**
- Strategy, Singleton, Observer, Adapter e Composite.
- Scrum e testes de software.

### Prioridade 3 — manter em revisão

- Sustentabilidade, inclusão digital, ética e tecnologia.
- IA e sociedade, mundo do trabalho.
- Interpretação de gráficos, tabelas, porcentagem e estatística básica.

### Prioridade 4 — preservar os pontos fortes

- Overfitting e underfitting.
- Criptografia assimétrica e assinatura digital.
- LGPD e segurança da informação.
- Propriedades ACID.

## 6. Ciclo de estudos de quatro semanas

### Semana 1 — Fundamentos de Computação
- [ ] Notação Big O e análise de algoritmos.
- [ ] Pilhas, filas e listas.
- [ ] Árvores binárias e percursos.
- [ ] Grafos, BFS, DFS e caminhos mínimos.

### Semana 2 — Redes, Sistemas Operacionais e Lógica
- [ ] TCP e UDP.
- [ ] Endereçamento IPv4 e subnetting.
- [ ] Deadlocks e algoritmo do banqueiro.
- [ ] Lógica proposicional.
- [ ] Autômatos e linguagens formais.

### Semana 3 — Engenharia e Banco de Dados
- [ ] SQL: JOIN, GROUP BY e HAVING.
- [ ] Normalização e formas normais.
- [ ] Transações e ACID.
- [ ] Design Patterns.
- [ ] Scrum e testes de software.

### Semana 4 — Revisão e simulação
- [ ] Revisar os conteúdos com maior dificuldade.
- [ ] Resolver questões anteriores do ENADE.
- [ ] Fazer um simulado completo cronometrado.
- [ ] Treinar respostas discursivas.
- [ ] Corrigir erros e revisar os assuntos em que ainda houver dificuldade.

Uma rotina de aproximadamente 1h30 a 2h por dia pode ser uma referência, se compatível com sua disponibilidade. Procure resolver exercícios depois de estudar cada conteúdo.

## 7. Avaliação final

Com 43,48% de aproveitamento, sua preparação ainda precisa avançar antes da prova real. O principal ponto de atenção é a concentração de erros em fundamentos de Computação, especialmente algoritmos e estruturas de dados, redes e lógica.

Uma meta de preparação para o próximo simulado pode ser:

| Indicador | Resultado atual | Próxima meta |
|---|---:|---:|
| Acertos | 10 | 16 |
| Aproveitamento | 43,48% | 69,57% |
| Nota proporcional | 4,35 | 6,96 |

Essa meta é um objetivo de estudo, não uma previsão da nota oficial do ENADE.

**Recomendação:** antes de fazer outro simulado completo, estude os conteúdos em que errou, resolva exercícios específicos e só então volte a testar seu desempenho. O objetivo é aprender a resolver as questões, não apenas memorizar o gabarito.