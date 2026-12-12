
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Java: design e testes

## Resultado de aprendizagem

Nesta etapa, você organiza código para alterar regras com menos risco, testa comportamentos e reconhece recursos avançados da linguagem sem usá-los apenas por novidade.

## 1. Composição, herança e padrões

Imagine que um pedido precisa calcular frete. Se `Pedido` cria um serviço de transportadora concreto, trocar o fornecedor exige alterar a própria regra do pedido. Se o pedido recebe uma colaboração bem definida, o teste pode usar uma implementação controlada e a aplicação pode escolher outro serviço.

Composição reúne objetos que colaboram sem afirmar que um é o outro. Herança representa uma relação “é um” quando o subtipo respeita o contrato da classe base. Composição costuma facilitar troca de dependência e teste.

Padrões descrevem respostas recorrentes; escolha-os quando o problema aparecer:

- **Builder:** constrói objetos em etapas claras, especialmente quando há muitos parâmetros opcionais.
- **Factory / Abstract Factory:** centraliza a criação de objetos relacionados quando o cliente não deve depender de classes concretas.
- **Singleton:** restringe uma instância, mas pode esconder estado compartilhado e dificultar testes.
- **Composite:** permite tratar objetos individuais e composições por uma interface comum.

Inversão de controle transfere a criação ou orquestração para um contêiner ou componente externo. Injeção de dependência fornece as colaborações necessárias à classe. Em Spring, injeção pelo construtor torna dependências explícitas e permite substituí-las em testes. Não introduza um contêiner para resolver uma dependência que uma chamada simples já resolve com clareza.

## 2. Testes, cobertura e TDD

Um teste unitário verifica uma unidade em isolamento; um teste de componente verifica uma parte integrada; um teste de integração verifica fronteiras como banco ou API. Cobertura mostra quais trechos foram executados, não se as verificações detectariam uma regra incorreta.

Para uma regra de preço, comece por uma entrada e uma expectativa que outra pessoa possa conferir. Depois acrescente limites e casos inválidos. O teste deve descrever comportamento importante, não detalhes internos que podem mudar sem afetar a experiência.

TDD é o ciclo **falha observada → menor mudança para passar → refatoração mantendo o comportamento**. Se o teste passa antes da implementação, talvez não esteja cobrindo o requisito. Isole bancos e serviços externos para que a execução seja previsível.

## 3. Genéricos

Generics permitem reutilizar algoritmos mantendo tipos conhecidos durante a compilação. A classe recebe um parâmetro `T` e pode guardar diferentes tipos sem convertê-los manualmente:

    class Caixa<T> {
        private final T valor;

        Caixa(T valor) {
            this.valor = valor;
        }

        T obter() {
            return valor;
        }
    }

Uma `Caixa<String>` retorna uma string sem cast explícito. Wildcards aceitam famílias de tipos, mas a relação entre leitura e escrita deve ser entendida antes de flexibilizar uma assinatura.

## 4. Anotações, reflexão, lambdas e streams

Anotações acrescentam metadados, como configurar um framework ou identificar código de teste. Reflexão permite inspecionar tipos em execução; é poderosa, mas pode esconder dependências e exige atenção a desempenho, segurança e encapsulamento.

Uma lambda representa comportamento conciso que pode ser passado como valor. Streams descrevem operações sobre sequências, como filtrar e transformar. Este exemplo seleciona nomes com pelo menos cinco letras:

    List<String> nomes = List.of("Ana", "Breno", "Caio");
    List<String> filtrados = nomes.stream()
        .filter(nome -> nome.length() >= 5)
        .toList();

O resultado contém `Breno`. Leia da fonte para o resultado: obtenha o fluxo, mantenha os nomes que passam na condição e forme a lista final. Evite efeitos colaterais que tornem a ordem difícil de entender. Confira a versão Java do projeto, pois recursos e métodos disponíveis variam entre lançamentos.

## Prática guiada

Uma classe `Pedido` cria seu próprio `ClienteService`, `Banco` e serviço de e-mail no construtor. O teste precisa acessar a rede e o banco antes de conferir o cálculo do total.

### Resposta comentada

A classe decide como obter colaboradores concretos. Isso mistura regra, infraestrutura e efeitos externos. Receba abstrações pelo construtor para deixar dependências visíveis e permitir substitutos controlados em testes.

Isso não significa que tudo precise de uma interface. Crie uma abstração quando a dependência varia, precisa ser isolada ou representa um contrato relevante. Um objeto sem variação pode continuar simples.

## Projeto

Refatore o CRUD em memória da nota Java anterior. Mova regras para serviços com responsabilidades claras. Crie um repositório genérico apenas se houver benefício e teste regras de preço, estoque e pedidos inválidos.

Inclua um exemplo de composição e explique por que não usou herança. Compare o comportamento antes e depois da refatoração para mostrar que a estrutura mudou sem alterar o resultado esperado.

## Fontes

- [EBAC — padrões, DI, testes, genéricos, reflexão, lambdas e streams](https://ebaconline.com.br/it-start)
- [Dev.java — linguagem e coleções](https://dev.java/learn/)
- [Spring Boot — tutorial da primeira aplicação](https://docs.spring.io/spring-boot/tutorial/first-application/)
- [Jakarta Persistence — especificação](https://jakarta.ee/specifications/persistence/)

## Próxima etapa

Persista os modelos em bancos na nota [[16 - Fase 2 - Full Stack Java - Persistência]].

---
