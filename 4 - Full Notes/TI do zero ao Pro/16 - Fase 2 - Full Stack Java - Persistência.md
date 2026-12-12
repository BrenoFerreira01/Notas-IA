
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Java: persistência

## Resultado de aprendizagem

Nesta etapa, você modela dados relacionais, altera esquemas e registros com SQL, mapeia entidades Java para tabelas com JPA e compara um banco de documentos para uma necessidade específica.

## 1. Modelo relacional

Uma entidade representa um conceito do domínio; seus atributos viram colunas; relacionamentos usam chaves. Antes de criar tabelas, defina a granularidade: cada linha representa um pedido, um item de pedido ou um produto?

A chave primária identifica uma linha. A chave estrangeira mantém uma referência. Restrições `NOT NULL`, `UNIQUE` e `CHECK` protegem regras que precisam valer mesmo se outra parte do sistema gravar dados.

    CREATE TABLE produto (
      id BIGINT PRIMARY KEY,
      nome VARCHAR(120) NOT NULL,
      preco DECIMAL(10, 2) NOT NULL CHECK (preco >= 0)
    );

    CREATE INDEX idx_produto_nome ON produto (nome);

Neste exemplo, o banco rejeita produto sem nome ou com preço negativo. O índice pode ajudar a localizar produtos por nome, mas ocupa armazenamento e torna gravações mais caras. Meça com um volume representativo antes de concluir que a consulta melhorou.

DDL cria ou altera estruturas; DML consulta e modifica registros. Prepare migrações revisáveis e use transações para mudanças que precisam ser atômicas. Consulte o plano de execução para compreender uma consulta em vez de adivinhar que índice falta.

## 2. ORM, JPA e repositórios

Um ORM mapeia objetos a registros. Jakarta Persistence (JPA) define APIs e conceitos de persistência; Hibernate é uma implementação conhecida. Uma entidade representa estado persistido e relações que você escolheu explicitar.

    @Entity
    class Produto {
        @Id
        @GeneratedValue
        private Long id;

        @Column(nullable = false)
        private String nome;
    }

O exemplo descreve um produto com identificador gerado e nome obrigatório. Em uma aplicação, complete construtores, acessos e regras conforme o framework e o projeto. Repositórios encapsulam operações; evite consultas sem limite ou carregamento de relações que ainda não são necessárias.

Transações delimitam operações que devem acontecer por inteiro. Teste a integração com banco isolado, verificando migrações, chaves, restrições e consulta produzida. Um banco em memória pode não reproduzir todos os comportamentos do banco escolhido.

## 3. NoSQL e MongoDB

Um banco de documentos guarda estruturas flexíveis. MongoDB pode ser adequado quando o formato e o padrão de acesso favorecem documentos; ainda assim, você precisa modelar.

Para decidir entre embutir uma relação ou guardar uma referência, considere tamanho, frequência de atualização e consultas. Se cada leitura precisa do pedido e de seus itens, embutir pode simplificar a leitura. Se um catálogo é compartilhado por muitos pedidos, referências podem evitar cópias inconsistentes. Essas escolhas dependem do uso e das garantias necessárias.

Compare a mesma funcionalidade nos dois modelos. Liste as consultas frequentes, os campos que mudam juntos, como impedir duplicidade e qual consistência o produto exige.

NoSQL não significa ausência de esquema ou de regras.

## Exercício e gabarito

Uma tabela de itens de pedido repete o nome atual do produto em cada linha. Que risco isso cria?

**Gabarito:** o nome pode ser atualizado em algumas linhas e permanecer antigo em outras. Uma referência à tabela de produtos mantém o nome atual em um lugar. Porém, uma venda pode precisar guardar descrição e preço históricos para registrar exatamente o que foi comprado. A regra depende do domínio e precisa ser documentada.

## Projeto

Modele clientes, produtos, pedidos e itens. Implemente CRUD, restrições, uma consulta de agregação, migrações e testes de integração. Adicione uma comparação curta com um documento MongoDB para o catálogo e justifique a solução escolhida. Não conclua que uma tecnologia vence em todos os casos.

## Fontes

- [EBAC — entidades, repositórios, SQL, ORM/JPA e MongoDB](https://ebaconline.com.br/it-start)
- [PostgreSQL — tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [Jakarta Persistence — especificação](https://jakarta.ee/specifications/persistence/)
- [MongoDB — manual](https://www.mongodb.com/docs/manual/)
- [Dev.java — persistência e Java](https://dev.java/learn/)

## Próxima etapa

Use esses dados em uma aplicação web e em um exercício de arquitetura: [[17 - Fase 2 - Full Stack Java - Aplicações e sistemas]].

---
