
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Java: design e testes

## Resultado de aprendizagem

Organizar código para que regras possam ser alteradas com menor risco, testar comportamentos e reconhecer recursos avançados da linguagem sem usá-los apenas por novidade.

## 1. Composição, herança e padrões

Use composição quando um objeto precisa colaborar com outro sem assumir que é o mesmo tipo. Herança é adequada quando a relação “é um” respeita o contrato da classe base. Composição costuma facilitar troca de dependência e teste.

Padrões aparecem para problemas recorrentes:

- **Builder:** construir objetos com parâmetros nomeados e etapas claras.
- **Factory / Abstract Factory:** concentrar a criação de objetos relacionados quando o cliente não deve depender de classes concretas; compare custo e simplicidade antes de aplicar.
- **Singleton:** restringir uma instância, mas pode esconder estado compartilhado e dificultar testes; use com justificativa.
- **Composite:** tratar objetos individuais e composições por uma interface comum.

Inversão de controle transfere a criação ou orquestração a um contêiner ou componente externo. Injeção de dependência fornece as colaborações para a classe. Em Spring, injeção pelo construtor torna dependências explícitas e facilita substituí-las em testes.

## 2. Testes, cobertura e TDD

Teste unitário verifica uma unidade em isolamento; teste de componente verifica uma parte integrada; teste de integração verifica fronteiras como banco ou API. Cobertura mostra quais trechos foram executados, não se as asserções detectariam um erro. Teste primeiro uma regra com exemplo claro e uma expectativa observável.

TDD é o ciclo **falha observada → menor mudança para passar → refatoração mantendo o comportamento**. Se o teste passa antes da implementação, talvez não esteja cobrindo o requisito. Não deixe teste de integração depender de serviços ou dados reais.

## 3. Genéricos

Generics permitem reutilizar algoritmos com tipos conhecidos em compilação:

    class Caixa<T> {
        private final T valor;

        Caixa(T valor) {
            this.valor = valor;
        }

        T obter() {
            return valor;
        }
    }

Tipos genéricos reduzem casts e tornam contratos mais expressivos. Wildcards ajudam a aceitar famílias de tipos, mas a relação de leitura e escrita deve ser entendida antes de flexibilizar uma assinatura.

## 4. Anotações, reflexão, lambdas e streams

Anotações acrescentam metadados, como configurar um framework ou identificar código de teste. Reflexão permite inspecionar tipos em execução; é poderosa, mas pode esconder dependências e exige cuidado com desempenho, segurança e encapsulamento.

Lambda representa comportamento conciso que pode ser passado como valor. Streams descrevem operações sobre sequências, como filtrar e transformar; evite efeitos colaterais que tornem a ordem difícil de entender.

    List<String> nomes = List.of("Ana", "Breno", "Caio");
    List<String> filtrados = nomes.stream()
        .filter(nome -> nome.length() >= 5)
        .toList();

Conferir versão da linguagem é importante: métodos disponíveis e sintaxe mudam entre lançamentos.

## Prática guiada

Uma classe Pedido cria seu próprio ClienteService, Banco e serviço de e-mail no construtor. Por que isso torna o teste difícil?

### Resposta comentada

A classe decide como obter colaboradores concretos; isso acopla regra, infraestrutura e efeitos externos. Receber abstrações pelo construtor deixa dependências explícitas e permite usar substitutos controlados em testes. Não significa que tudo precise de uma interface: limite o desenho ao que varia ou precisa de isolamento.

## Projeto

Refatore o CRUD em memória da nota Java anterior: mova regras para serviços com responsabilidade clara, crie um repositório genérico apenas se houver benefício e teste regras de preço, estoque e pedidos inválidos. Inclua ao menos um exemplo de composição e explique por que não usou herança.

## Fontes

- [EBAC — padrões, DI, testes, genéricos, reflexão, lambdas e streams](https://ebaconline.com.br/it-start)
- [Dev.java — linguagem e coleções](https://dev.java/learn/)
- [Spring Boot — tutorial da primeira aplicação](https://docs.spring.io/spring-boot/tutorial/first-application/)
- [Jakarta Persistence — especificação](https://jakarta.ee/specifications/persistence/)

## Próxima etapa

Persista os modelos em bancos na nota [[16 - Fase 2 - Full Stack Java - Persistência]].
