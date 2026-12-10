
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Java: persistência

## Resultado de aprendizagem

Modelar dados relacionais, manipular esquema e registros com SQL, mapear entidades Java para tabelas com JPA e comparar um banco de documentos para uma necessidade específica.

## 1. Modelo relacional

Uma entidade representa um conceito do domínio; atributos tornam-se colunas; relacionamentos usam chaves. Defina a granularidade e as regras antes de criar tabelas. Chave primária identifica uma linha; chave estrangeira mantém referência; restrições NOT NULL, UNIQUE e CHECK protegem invariantes.

    CREATE TABLE produto (
      id BIGINT PRIMARY KEY,
      nome VARCHAR(120) NOT NULL,
      preco DECIMAL(10, 2) NOT NULL CHECK (preco >= 0)
    );

DDL cria ou altera estruturas; DML consulta e modifica dados. Prepare migrações revisáveis. Índices podem acelerar filtros e ordenações, com custo de armazenamento e gravação. Use plano de execução e carga representativa antes de afirmar que a consulta melhorou.

## 2. ORM, JPA e repositórios

ORM mapeia objetos a registros. Jakarta Persistence (JPA) define APIs e conceitos para persistência; Hibernate é uma implementação conhecida. Uma entidade deve representar estado persistido e relações com intenção clara. Repositórios encapsulam operações; evite expor consultas sem limite ou carregar grafo inteiro sem medir.

Exemplo conceitual:

    @Entity
    class Produto {
        @Id
        @GeneratedValue
        private Long id;

        @Column(nullable = false)
        private String nome;
    }

Transações delimitam operações que precisam ser atômicas. Teste integração com banco isolado, verificando migrações, chaves, restrições e consulta produzida. Um teste em memória pode não reproduzir todo comportamento do banco escolhido.

## 3. NoSQL e MongoDB

Banco de documentos guarda estruturas flexíveis em documentos. MongoDB pode ser adequado quando formato e padrão de acesso favorecem documentos; ainda é preciso modelar. Decida se uma relação fica embutida ou referenciada considerando tamanho, atualização e consultas. NoSQL não significa ausência de esquema ou consistência.

Compare a mesma funcionalidade nos dois modelos: quais consultas são comuns? Que campos mudam juntos? Como impedir duplicidade? Qual consistência o produto exige? Teste consultas e operadores com dados fictícios.

## Exercício e gabarito

Uma tabela de itens de pedido repete nome do produto em cada linha. Que risco isso cria?

**Gabarito:** atualização inconsistente e divergência de informação. Uma referência a produto pode normalizar dados atuais, mas uma venda talvez precise guardar uma descrição e preço históricos para preservar o que foi comprado. A regra depende do domínio e precisa ser documentada.

## Projeto

Modele clientes, produtos, pedidos e itens. Implemente CRUD, constraints, uma consulta de agregação, migrações e testes de integração. Adicione uma comparação curta com um documento MongoDB para o catálogo e justifique qual solução escolheu. Não conclua que uma tecnologia vence em geral.

## Fontes

- [EBAC — entidades, repositórios, SQL, ORM/JPA e MongoDB](https://ebaconline.com.br/it-start)
- [PostgreSQL — tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [Jakarta Persistence — especificação](https://jakarta.ee/specifications/persistence/)
- [MongoDB — manual](https://www.mongodb.com/docs/manual/)
- [Dev.java — persistência e Java](https://dev.java/learn/)

## Próxima etapa

Use esses dados em uma aplicação web e em um exercício de arquitetura: [[17 - Fase 2 - Full Stack Java - Aplicações e sistemas]].
