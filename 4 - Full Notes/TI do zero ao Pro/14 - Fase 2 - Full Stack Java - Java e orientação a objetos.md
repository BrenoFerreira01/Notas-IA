
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Java: Java e orientação a objetos

## Resultado de aprendizagem

Ao concluir esta etapa, você vai preparar o JDK e uma IDE, escrever programas com fluxo de controle, modelar objetos e usar coleções para resolver problemas pequenos.

## 1. Ambiente e primeiro programa

O JDK reúne ferramentas para compilar e executar Java. Uma IDE ajuda a navegar, refatorar e depurar; aprenda também a reconhecer o que o compilador e os comandos de build fazem. Escolha uma versão compatível com o exercício e registre-a no projeto.

O primeiro programa define uma classe, declara o ponto de entrada `main` e imprime uma mensagem:

    public class Main {
        public static void main(String[] args) {
            System.out.println("Olá, Java");
        }
    }

O compilador verifica se o código respeita a sintaxe e os tipos. Depois, a máquina virtual executa o programa. Quando algo falha, leia a primeira mensagem do compilador e localize a linha indicada antes de alterar várias coisas ao mesmo tempo.

Java pede tipos explícitos. `int`, `double` e `boolean` são exemplos de tipos primitivos; `String` e objetos são referências. Conversão e comparação dependem do tipo. Use nomes claros e constantes para valores que representam uma regra do produto.

## 2. Controle de fluxo e coleções

Use `if/else` para decisões, `for` para intervalos conhecidos, `while` para uma condição e métodos para dividir um comportamento em partes. Uma classe pode receber campos, construtores e métodos. Exceções representam situações que uma operação não conseguiu completar; não capture qualquer erro e ignore-o.

Escolha uma coleção pela regra dos dados:

- **List:** mantém uma sequência ordenada e permite repetição.
- **Set:** evita duplicatas de acordo com a regra de igualdade.
- **Map:** associa uma chave a um valor.

    import java.util.ArrayList;
    import java.util.HashMap;
    import java.util.List;
    import java.util.Map;

    List<String> produtos = new ArrayList<>();
    produtos.add("caderno");
    produtos.add("caneta");

    Map<String, Integer> estoque = new HashMap<>();
    estoque.put("caderno", 8);

Depois de inserir o caderno, `estoque.get("caderno")` devolve `8`. Uma busca por uma chave inexistente pode devolver `null`; decida como tratar esse caso. Use `equals` e `hashCode` de forma consistente para objetos usados como chaves. Não dependa da ordem de um conjunto que não promete essa ordem.

## 3. Orientação a objetos

Uma classe define estado e comportamento; uma instância representa um objeto específico. Encapsular significa proteger regras internas com uma interface pequena. Composição conecta objetos que colaboram. Herança especializa um tipo e cria acoplamento, por isso precisa preservar o contrato da classe base.

Uma interface declara um contrato que diferentes implementações podem cumprir. Dependa de uma abstração quando isso reduzir dependência concreta; não crie uma interface para cada classe sem um motivo.

O carrinho abaixo mantém seus próprios itens. Em vez de permitir alteração externa direta da lista, ele oferece métodos que deixam explícita a forma de adicionar e consultar:

    class Item { }

    class Carrinho {
        private final List<Item> itens = new ArrayList<>();

        void adicionar(Item item) {
            if (item == null) {
                throw new IllegalArgumentException("item obrigatório");
            }
            itens.add(item);
        }

        int quantidadeDeItens() {
            return itens.size();
        }
    }

O campo `private` impede outro código de substituir a lista diretamente. O método `adicionar` protege a regra de que não aceitamos `null`. Esse tipo de limite torna a classe mais fácil de manter quando novas regras forem acrescentadas.

## 4. Git e primeiro CRUD

Controle de versão registra a evolução do código. Faça commits relacionados e leia as diferenças antes de enviar ao GitHub. Não inclua tokens ou dados pessoais.

Para praticar CRUD — criar, listar, atualizar e remover — implemente primeiro um cadastro em memória. Use uma lista para os registros e escreva cada operação como uma ação com resultado observável. Depois descreva o que muda quando os dados deixam de caber na memória ou precisam continuar disponíveis após reiniciar o programa.

### Exercício e gabarito

Uma coleção de clientes contém duas entradas com o mesmo e-mail. Que estrutura e regra poderiam evitar a repetição?

**Gabarito:** valide unicidade na regra de cadastro e use uma chave normalizada de e-mail, ou um `Set` com igualdade coerente. Em produção, a restrição de unicidade também precisa existir no banco para proteger contra gravações concorrentes.

## Projeto

Implemente em memória o cadastro de clientes, produtos e pedidos. Use classes para representar conceitos, uma interface simples para operações de repositório somente se ela trouxer valor, e testes para regras críticas. Escreva como executar e o que ainda não persiste.

## Fontes

- [EBAC — Java, JDK, IDE, coleções, orientação a objetos e Git](https://ebaconline.com.br/it-start)
- [Dev.java — aprender Java](https://dev.java/learn/)
- [Maven — primeiros passos](https://maven.apache.org/guides/getting-started/)
- [GitHub Docs — criar repositório](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## Próxima etapa

Organize o desenho e reduza o risco de mudança em [[15 - Fase 2 - Full Stack Java - Design e testes]].

---
