
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 1 — exploração das áreas de TI

## Resultado de aprendizagem

Nesta etapa, você vai experimentar cinco frentes antes de escolher uma especialização: análise de dados, ciência de dados, front-end, back-end e qualidade de software. Todas as atividades usam o mesmo cenário — uma loja de bairro que recebe pedidos pela internet. Isso ajuda a comparar o trabalho de cada área sem trocar de problema a cada seção.

## Como as áreas colaboram

Imagine que algumas pessoas não conseguem concluir um pedido. Primeiro, a equipe precisa localizar o que está acontecendo. A tela pode não responder, a API pode rejeitar o pedido, o estoque pode estar desatualizado ou o indicador pode contar pedidos de um jeito diferente do que a equipe imagina.

Cada área investiga uma parte e compartilha evidências. Front-end observa a interação; back-end verifica as regras e a comunicação com o banco; QA organiza riscos e testa o fluxo; análise de dados mede em qual etapa as pessoas desistem. Ciência de dados só é necessária se houver uma pergunta de previsão que dados confiáveis possam responder. Uma função não substitui as outras.

### Análise de dados

A pessoa analista transforma uma pergunta operacional em métricas, consultas e explicações. “Em qual etapa as pessoas abandonam o pedido?” é mais útil que “olhe os números”, porque aponta para uma decisão que a equipe pode tomar.

Antes de comparar meses, combine o que significa “pedido concluído”, qual período está incluído e quais canais entram na conta. Uma taxa sem denominador ou contexto pode parecer precisa e ainda assim induzir a equipe ao erro.

**Experimente:** com 100 visitas e 20 pedidos concluídos, a conversão é `20 ÷ 100 = 20%`. Antes de comparar esse resultado com outro mês, verifique tráfego, canal, período, definição de pedido e eventos duplicados. Se as regras forem diferentes, a comparação não é justa.

### Ciência de dados

A pessoa cientista investiga padrões e constrói modelos quando prever ou classificar algo ajuda a tomar uma decisão. O modelo estima um resultado com base em exemplos; não prova que uma coisa causou outra e não elimina a necessidade de conferir dados e erros.

Para prever atraso de entrega, use apenas informações disponíveis no momento em que a previsão será feita. Se o modelo receber a data real de entrega, verá a resposta antes de tentar prevê-la. Isso é **vazamento de dados**: uma informação que não estaria disponível no uso real entra no treinamento e faz o desempenho parecer melhor do que é.

**Experimente:** defina o resultado que deseja prever, duas entradas disponíveis antes da previsão e uma medida de erro. Uma resposta possível é prever atraso (sim/não) usando distância e modalidade, depois comparar precisão e recall em uma amostra separada. A data real de entrega não pode ser uma entrada.

### Front-end

A pessoa desenvolvedora front-end constrói a interface que a clientela vê no navegador. HTML descreve a estrutura, CSS controla a apresentação e JavaScript responde a interações. A tela também precisa funcionar com teclado e leitor de tela, carregar em conexões lentas e explicar quando algo falha.

**Experimente:** desenhe um formulário de pedido com nome fictício do item, quantidade e botão. Antes de escrever código, descreva três estados que a tela deve comunicar: pronta para envio, enviando e erro. Essa sequência evita que o botão pareça não funcionar enquanto o pedido está sendo processado. A fundação de web está em [[10 - Fase 2 - Base web compartilhada]].

### Back-end

A pessoa desenvolvedora back-end recebe requisições, valida regras, protege dados e conversa com serviços e bancos. Mesmo que a interface impeça quantidade negativa, a API precisa conferir esse valor também: uma requisição pode chegar de outro programa ou ser alterada antes de ser enviada.

**Experimente:** descreva uma chamada `POST /pedidos` com o produto e a quantidade no corpo da requisição. Se houver estoque, a resposta deve confirmar a criação e devolver um identificador. Se não houver, o serviço deve explicar o erro sem criar um pedido parcial.

### Full stack

Uma pessoa desenvolvedora full stack integra interface, API e persistência. Isso não significa conhecer todas as tecnologias nem trabalhar sem outras pessoas. Significa compreender os limites entre camadas e conseguir entregar um fluxo pequeno de ponta a ponta.

**Experimente:** desenhe o caminho de um clique em “Comprar”: formulário → requisição HTTP → validação → banco → resposta → confirmação na tela. Marque uma falha que cada camada poderia produzir e indique que evidência ajudaria a investigá-la.

### Qualidade de software (QA)

QA ajuda a equipe a prevenir defeitos, esclarecer critérios e reunir evidências. Testar não é apenas procurar bugs no fim. Revisão, teste exploratório, automação e análise de risco podem acontecer enquanto o produto está sendo pensado e construído.

Um bom caso de teste descreve uma situação, uma ação e um resultado observável. Assim, duas pessoas conseguem comparar o que esperavam com o que aconteceu.

**Experimente:** escreva um cenário para um pedido com quantidade positiva:

    Cenário: pedido com quantidade positiva
      Dado que existe estoque do item
      Quando a pessoa confirma 2 unidades
      Então o sistema registra o pedido e reduz o estoque em 2

Adicione casos para quantidade zero, falta de estoque e envio repetido. No último caso, verifique se um clique duplo cria duas compras. Veja a trilha [[07 - Fase 2 - Qualidade de Software - Fundamentos e estratégia]].

## Escolhendo uma trilha

Depois de fazer as cinco experiências, anote de 1 a 5 quanto cada atividade despertou vontade de continuar, interesse pelo tipo de problema e curiosidade para tentar algo mais difícil. Use a nota para comparar suas próprias impressões, não para decidir automaticamente.

Confira também o que você produziu. Talvez tenha gostado de investigar por que o total está errado, ou de desenhar como o pedido chega ao serviço. A preferência pode mudar quando você conhece uma nova parte do trabalho. Conversas com profissionais e novas experiências ajudam mais que um questionário isolado.

## Exercício de integração

Escreva uma página para a loja fictícia, defina um endpoint de pedido, um indicador de conversão, uma pergunta que justificaria um modelo e três casos de teste. Indique qual atividade você gostaria de aprofundar.

**Resposta de referência:** a página coleta o identificador do produto e a quantidade; `POST /pedidos` valida estoque; conversão é pedidos concluídos divididos por sessões elegíveis; uma previsão só se justifica se houver decisão concreta (por exemplo, estimativa de demanda) e dados sem vazamento; casos de teste cobrem sucesso, estoque insuficiente e quantidade inválida. A preferência pode variar; não há escolha “certa”.

## Fontes

- [EBAC — programa da Fase 1: Dados, Front-end, Back-end, Full Stack e QA](https://ebaconline.com.br/it-start)
- [MDN — aprenda desenvolvimento web](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- [ISTQB — fundamentos e ciclo de testes](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/)

## Navegação

- [[01 - Fase 1 - Pensamento computacional e lógica]]
- [[00 - Comece aqui]]

---
