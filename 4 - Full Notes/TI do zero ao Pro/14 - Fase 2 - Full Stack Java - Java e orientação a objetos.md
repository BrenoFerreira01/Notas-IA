
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Java: Java e orientação a objetos

## Resultado de aprendizagem

Preparar o JDK e uma IDE, escrever programas Java com fluxo de controle, modelar objetos e usar coleções para resolver problemas pequenos.

## 1. Ambiente e primeiro programa

JDK inclui ferramentas para compilar e executar Java. Uma IDE ajuda a navegar, refatorar e depurar; aprenda também a reconhecer o que o compilador e os comandos de build fazem. Escolha uma versão suportada para o exercício e registre-a no projeto.

    public class Main {
        public static void main(String[] args) {
            System.out.println("Olá, Java");
        }
    }

Java exige declarar tipos. Tipos primitivos incluem int, double e boolean; String e objetos são referências. Conversões e igualdade dependem do tipo. Use nomes claros e constantes para valores que representam regra de negócio.

## 2. Controle de fluxo e coleções

Use if/else para decisões, for para intervalos conhecidos, while para condição e métodos para decompor comportamento. Classes recebem campos, construtores e métodos. Exceções expressam situações que uma operação não conseguiu completar; não capture tudo e ignore.

Collections:

- **List:** sequência ordenada que permite repetição.
- **Set:** coleção sem duplicatas segundo a regra de igualdade.
- **Map:** associação entre chave e valor.

    import java.util.ArrayList;
    import java.util.HashMap;
    import java.util.List;
    import java.util.Map;

    List<String> produtos = new ArrayList<>();
    produtos.add("caderno");
    produtos.add("caneta");

    Map<String, Integer> estoque = new HashMap<>();
    estoque.put("caderno", 8);

Use equals e hashCode de forma consistente para valores e chaves de objetos. Não dependa da ordem de um conjunto que não promete essa ordem.

## 3. Orientação a objetos

Uma classe define estado e comportamento; uma instância representa um objeto específico. Encapsular é proteger invariantes do objeto com uma interface pequena. Composição conecta objetos que colaboram; herança especializa um tipo e cria acoplamento, por isso precisa de uma relação de substituição coerente.

Interfaces declaram um contrato que implementações podem cumprir. Prefira depender de uma abstração quando isso reduz dependência concreta; não crie interface para cada classe sem um motivo.

Exemplo conceitual:

    class Item { }

    class Carrinho {
        private final List<Item> itens = new ArrayList<>();

        void adicionar(Item item) {
            itens.add(item);
        }

        int quantidadeDeItens() {
            return itens.size();
        }
    }

## 4. Git e primeiro CRUD

Controle de versão registra a evolução do código. Faça commits relacionados e leia as diferenças antes de enviar ao GitHub. Não inclua tokens ou dados pessoais. Para praticar, implemente em memória um cadastro com criar, listar, atualizar e remover; descreva o que muda quando os dados deixam de caber na memória e passam a ser persistidos.

### Exercício e gabarito

Uma coleção de clientes contém duas entradas com o mesmo e-mail. Que estrutura e regra poderiam evitar a repetição?

**Gabarito:** valide unicidade na regra de cadastro e use uma chave normalizada de e-mail, ou crie um Set com igualdade coerente. Em produção, a restrição de unicidade também precisa existir no banco para proteger contra gravações concorrentes.

## Projeto

Implemente em memória o cadastro de clientes, produtos e pedidos. Use classes para representar conceitos, uma interface simples para operações de repositório quando trouxer valor e testes para regras críticas. Escreva como executar e o que ainda não persiste.

## Fontes

- [EBAC — Java, JDK, IDE, coleções, orientação a objetos e Git](https://ebaconline.com.br/it-start)
- [Dev.java — aprender Java](https://dev.java/learn/)
- [Maven — primeiros passos](https://maven.apache.org/guides/getting-started/)
- [GitHub Docs — criar repositório](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## Próxima etapa

Evolua o desenho e a qualidade do código em [[15 - Fase 2 - Full Stack Java - Design e testes]].
