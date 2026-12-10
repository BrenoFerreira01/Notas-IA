
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 1 — exploração das áreas de TI

## Resultado de aprendizagem

Nesta etapa, você experimenta cinco frentes antes de escolher uma especialização: análise de dados, ciência de dados, front-end, back-end e qualidade de software. As atividades abaixo usam o mesmo produto fictício — uma pequena loja de bairro — para tornar as diferenças visíveis.

## Como as áreas colaboram

Imagine que clientes não conseguem concluir pedidos na loja. O time define primeiro o problema e o resultado desejado. A pessoa de front-end revisa a tela e suas interações; o back-end verifica API, regras e banco; QA identifica riscos e verifica correções. Analista de dados mede onde o fluxo falha. Cientista de dados só entra se houver uma pergunta preditiva que dados adequados possam responder. Nenhuma dessas funções trabalha isolada o tempo inteiro.

### Análise de dados

Transforma perguntas do negócio em métricas, consultas e explicações. Exemplo: “Em qual etapa as pessoas abandonam o pedido?” O trabalho inclui verificar definições, qualidade, período e cobertura dos dados; uma taxa sem denominador ou contexto engana.

**Experimente:** com 100 visitas e 20 pedidos concluídos, calcule a conversão: 20 / 100 = 20%. Pergunte que informações faltam antes de comparar com outro mês: tráfego, canal, período, definição de pedido e eventos duplicados.

### Ciência de dados

Investiga padrões e constrói modelos quando uma previsão ou classificação é útil. Um modelo não prova causa e não substitui validação. Para prever atraso de entrega, dados históricos devem representar o uso futuro e não conter vazamento do resultado.

**Experimente:** defina a variável que deseja prever, duas entradas disponíveis antes da previsão e uma forma de avaliar o erro. Resposta possível: prever atraso (sim/não) usando distância e modalidade; comparar recall e precisão numa amostra separada. Não inclua a data real de entrega como entrada.

### Front-end

Constrói a interface que a pessoa usa no navegador. HTML descreve estrutura, CSS apresentação e JavaScript comportamento. A experiência também depende de teclado, leitor de tela, velocidade e mensagens claras.

**Experimente:** desenhe um formulário de pedido com nome fictício do item, quantidade e botão. Liste três estados que a tela deve comunicar: pronto, enviando e erro. A fundação de web está em [[10 - Fase 2 - Base web compartilhada]].

### Back-end

Recebe requisições, valida regras, protege dados e conversa com serviços e bancos. Uma API não deve confiar que o navegador enviou valores válidos.

**Experimente:** descreva POST /pedidos com corpo contendo produto e quantidade. Resposta esperada: status de sucesso e identificador; estoque insuficiente deve gerar erro compreensível sem criar pedido.

### Full stack

Integra interface, API e persistência. “Saber tudo” não é requisito: é preciso entender os limites entre camadas, conversar com colegas e entregar um fluxo pequeno de ponta a ponta.

**Experimente:** desenhe o caminho de um clique em “Comprar”: formulário → requisição HTTP → validação → banco → resposta → confirmação na tela. Marque duas falhas possíveis e quem ajudaria a investigá-las.

### Qualidade de software (QA)

Ajuda a equipe a prevenir defeitos, esclarecer critérios e reunir evidências. Testar não é apenas procurar bugs no fim: revisão, teste exploratório, automação e análise de risco podem ocorrer ao longo do ciclo.

**Experimente:** escreva um cenário:

    Cenário: pedido com quantidade positiva
      Dado que existe estoque do item
      Quando a pessoa confirma 2 unidades
      Então o sistema registra o pedido e reduz o estoque em 2

Adicione casos para quantidade zero, falta de estoque e envio repetido. Veja a trilha [[07 - Fase 2 - Qualidade de Software - Fundamentos e estratégia]].

## Escolhendo uma trilha

Depois de fazer as cinco experiências, responda para cada uma de 1 a 5: “Quis continuar depois que a primeira parte terminou?”, “Gostei de investigar o tipo de problema?” e “Consigo imaginar uma próxima prática?”. Compare as respostas com o que você realmente produziu. Conversas com profissionais e novas experiências ajudam mais que um questionário isolado.

## Exercício de integração

Escreva uma página para uma loja fictícia, defina um endpoint de pedido, um indicador de conversão, uma pergunta que justificaria um modelo e três casos de teste. Indique qual parte você gostaria de aprofundar.

**Resposta de referência:** a página coleta o identificador do produto e a quantidade; POST /pedidos valida estoque; conversão é pedidos concluídos dividido por sessões elegíveis; uma previsão só se justifica se houver decisão concreta (por exemplo, estimativa de demanda) e dados sem vazamento; casos de teste cobrem sucesso, estoque insuficiente e quantidade inválida. A preferência pode variar; não há escolha “certa”.

## Fontes

- [EBAC — programa da Fase 1: Dados, Front-end, Back-end, Full Stack e QA](https://ebaconline.com.br/it-start)
- [MDN — aprenda desenvolvimento web](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- [ISTQB — fundamentos e ciclo de testes](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/)

## Navegação

- [[01 - Fase 1 - Pensamento computacional e lógica]]
- [[00 - Comece aqui]]
