
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Java: aplicações e sistemas

## Resultado de aprendizagem

Nesta nota, você monta uma aplicação server-side, entende o papel do build e dos servidores, publica uma API de vendas de demonstração e avalia quando uma arquitetura simples deixa de atender.

## 1. Maven, Gradle e build

Uma ferramenta de build resolve dependências e organiza tarefas de compilação, teste e empacotamento. Maven descreve o projeto em `pom.xml`; Gradle usa arquivos de build e plugins.

Quando você executa um build, a ferramenta reúne as dependências definidas e executa as etapas configuradas. Fixe versões conforme o projeto, revise as dependências e documente como repetir a compilação. Não copie versões antigas de um tutorial sem conferir se ainda recebem suporte.

## 2. Aplicações server-side e Spring Boot

Uma aplicação web pode gerar páginas no servidor ou responder JSON para uma interface separada. O servidor web recebe conexões e conteúdo; o servidor de aplicação executa código e regras. Um monólito organiza capacidades em um único processo implantável. Para muitos produtos, essa é uma forma válida e mais simples de começar.

Spring Boot simplifica a inicialização de uma aplicação Spring e pode fornecer um servidor integrado. Neste exemplo, o controller recebe uma chamada e delega a regra a um serviço:

    @RestController
    @RequestMapping("/produtos")
    class ProdutoController {
        private final ProdutoService service;

        ProdutoController(ProdutoService service) {
            this.service = service;
        }

        @GetMapping("/{id}")
        Produto obter(@PathVariable Long id) {
            return service.obter(id);
        }
    }

A rota identifica o recurso; `service` executa a busca. O código é ilustrativo: tipos de retorno, erros e autorização precisam fazer parte do contrato. Não exponha entidades internas sem revisar os campos que podem sair pela API. Inclua validação, respostas consistentes, observabilidade e controle de acesso.

## 3. Microssserviços e desenho de sistemas

Microssserviços dividem capacidades em serviços implantáveis separadamente. Isso pode aumentar a autonomia das equipes, mas acrescenta comunicação de rede, observabilidade distribuída, consistência, segurança, implantação e custo operacional. Um monólito modular pode atender às mesmas necessidades com menos partes móveis.

Antes de escolher arquitetura, escreva requisitos funcionais e não funcionais. Requisitos funcionais descrevem o que o produto faz; os não funcionais registram atributos como volume, latência, disponibilidade e consistência.

Use este roteiro para comparar alternativas:

1. Defina o que o sistema precisa fazer.
2. Estime volume, latência, disponibilidade e consistência desejados.
3. Desenhe componentes e fluxos de dados.
4. Registre onde falhas podem ocorrer e como o sistema se recupera.
5. Inclua privacidade, autorização e observabilidade.
6. Compare custo e trade-offs das opções.

## 4. Algoritmos avançados

Estruturas organizam dados de formas diferentes. Arrays permitem acesso por índice; árvores representam relações hierárquicas; heaps mantêm acesso eficiente a prioridades; grafos representam conexões. A escolha depende de como você consulta e altera os dados.

Notação Big O descreve como o custo cresce quando o tamanho da entrada cresce; não prevê o tempo exato de execução. Busca linear pode examinar até `n` itens, O(n). Busca binária reduz o intervalo pela metade a cada comparação, O(log n), mas exige uma lista ordenada.

### Algoritmo resolvido — busca binária

A entrada precisa estar em ordem crescente. Mantenha um intervalo possível; compare o meio e descarte a metade que não pode conter o alvo:

    static int buscaBinaria(int[] valores, int alvo) {
        int baixo = 0;
        int alto = valores.length - 1;

        while (baixo <= alto) {
            int meio = baixo + (alto - baixo) / 2;
            if (valores[meio] == alvo) {
                return meio;
            }
            if (valores[meio] < alvo) {
                baixo = meio + 1;
            } else {
                alto = meio - 1;
            }
        }
        return -1;
    }

Para `[3, 8, 12, 20, 31, 44, 57]`, procure `31`:

1. O meio está no índice 3 e contém 20. Como `20 < 31`, descarte a metade à esquerda.
2. O meio do intervalo restante está no índice 5 e contém 44. Como `44 > 31`, volte uma posição.
3. O índice 4 contém 31; o método devolve 4.

Uma lista vazia ou um alvo ausente devolve `-1`. O tempo de pior caso é O(log n); o espaço adicional é O(1). Se a lista não estiver ordenada, a premissa não vale e o resultado não é confiável.

Árvores de busca podem acelerar busca quando estão balanceadas; uma árvore desbalanceada pode se comportar como uma lista. Programação dinâmica armazena subresultados quando estados se repetem. Para estudá-la, identifique os estados, transições e caso-base antes de escrever o código.

## Estudo de arquitetura resolvido — encurtador de URL

Um encurtador recebe uma URL longa e devolve um código curto. Comece com um serviço e uma base relacional sob volume moderado. Separe as decisões para entender o que é necessário agora e o que só vale adicionar se medições pedirem.

| Parte | Primeira decisão | Trade-off a acompanhar |
|---|---|---|
| API | POST para criar e GET /{código} para redirecionar | Contrato simples; proteger criação contra abuso |
| Registro | Código único, destino, criação e expiração opcional | Restrição única evita colisão silenciosa |
| Geração | Gerar código candidato, tentar gravar e repetir se houver colisão | Contador é simples, porém previsível; aleatório reduz previsibilidade, mas exige tratar colisão |
| Leitura | Consultar registro e devolver redirecionamento | Leitura pode ser frequente; medir latência e falhas |
| Cache | Adicionar após medir repetição e gargalo | Ajuda links populares, mas remoção e expiração precisam invalidar cópias |
| Proteção | Permitir esquemas seguros, limitar criação e registrar abuso | Links podem ser usados em phishing; política e moderação fazem parte do produto |

O fluxo de criação valida a URL, gera um código, salva sob uma restrição de unicidade e devolve o link curto. A leitura procura o código, confere expiração e devolve redirecionamento ou “não encontrado”. Trate remoção, privacidade dos registros, falha de banco e destino malicioso.

A base monolítica é mais simples de operar no início. Distribuição só se justifica quando requisitos de escala, disponibilidade ou autonomia da equipe sustentarem esse custo.

**Exercício:** a equipe quer medir cliques por país. Liste finalidade, dados necessários, retenção, risco de identificação, controle de acesso e impacto na latência. Uma primeira versão pode usar contagem agregada por período; confirme se isso atende à decisão antes de coletar mais dados.

Para ampliar a prática, repita o roteiro para armazenamento de arquivos, feed social, transmissão de vídeo, corridas sob demanda e corretagem de ações. Estime leituras e escritas, disponibilidade, consistência, armazenamento, privacidade e recuperação. A meta é explicitar trade-offs, não copiar uma arquitetura famosa.

## Projeto final — API de vendas

Construa uma API com clientes, produtos, pedidos e itens; armazene dados em banco; valide regras de estoque; proteja operações; teste comportamentos críticos; documente execução, build, modelo, contrato e limites. Apresente uma decisão de design e explique uma alternativa que descartou.

## Fontes

- [EBAC — Maven, Gradle, aplicações web, Spring Boot, microsserviços e algoritmos](https://ebaconline.com.br/it-start)
- [Spring Boot — primeira aplicação](https://docs.spring.io/spring-boot/tutorial/first-application/)
- [Maven — primeiros passos](https://maven.apache.org/guides/getting-started/)
- [Gradle — guia do usuário](https://docs.gradle.org/current/userguide/getting_started_eng.html)
- [Dev.java — aprender Java](https://dev.java/learn/)
- [[Notação Big O]]
- [PostgreSQL — tutorial](https://www.postgresql.org/docs/current/tutorial.html)

## Navegação

- [[10 - Fase 2 - Base web compartilhada]]
- [[14 - Fase 2 - Full Stack Java - Java e orientação a objetos]]
- [[15 - Fase 2 - Full Stack Java - Design e testes]]
- [[16 - Fase 2 - Full Stack Java - Persistência]]
- [[00 - Comece aqui]]

---
