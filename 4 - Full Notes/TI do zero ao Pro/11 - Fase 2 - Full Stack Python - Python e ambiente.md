
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Python: Python e ambiente

## Resultado de aprendizagem

Nesta nota, você escreve scripts Python organizados, prepara um ambiente Linux, consulta PostgreSQL e acompanha o caminho entre a aplicação e o servidor web.

## 1. Python do zero

Python usa indentação para delimitar blocos. Comece com variáveis, strings, números, booleanos, listas, tuplas, conjuntos, dicionários, operadores, condicionais e loops. Depois, use funções para nomear regras e devolver resultados.

A função abaixo calcula desconto. Primeiro verifica se o preço é válido e se o percentual está entre 0 e 100. Só então calcula o novo preço:

    def preco_com_desconto(preco: float, percentual: float) -> float:
        if preco < 0 or not 0 <= percentual <= 100:
            raise ValueError("valores fora da regra do exercício")
        return preco * (1 - percentual / 100)

Com `preco_com_desconto(100, 15)`, o resultado é `85.0`. A validação existe para não calcular um desconto de 150% por acidente. Módulos e pacotes ajudam a agrupar código reutilizável; arquivos devem ser lidos e gravados com contexto para que sejam fechados corretamente.

Trate erros esperados com exceções específicas. Use classes quando estado e comportamento relacionados precisarem ficar juntos. Para operações simples, funções explícitas costumam ser mais diretas. Programação funcional pode ajudar quando funções sem efeitos colaterais deixam o raciocínio mais claro; não precisa ser aplicada a tudo.

Um ambiente virtual isola dependências por projeto. Guarde as instruções para recriá-lo, mas não inclua o próprio diretório virtual nem segredos no repositório. O [Tutorial oficial Python](https://docs.python.org/3/tutorial/) pressupõe noções básicas; use [[01 - Fase 1 - Pensamento computacional e lógica]] antes dele se for seu primeiro contato com algoritmos.

## 2. Linux e servidor

No terminal, navegue por diretórios, liste arquivos, leia logs e use permissões com atenção. Uma máquina virtual permite praticar sem alterar o sistema principal. Aprenda variáveis de ambiente, processos, portas e logs; não execute comandos copiados sem entender o alvo.

Uma aplicação pode ser executada por um servidor de aplicação e receber tráfego por um proxy reverso. Gunicorn é um servidor WSGI comum em aplicações Python síncronas; Nginx pode atuar como proxy e servir arquivos estáticos, conforme a arquitetura.

Uma página que abre no seu computador ainda não está pronta para internet pública. Produção envolve TLS, logs, atualizações, backups e gestão de segredos. Registre quais dessas decisões o seu exercício não cobre.

## 3. PostgreSQL, SQL e desempenho

Em um banco relacional, tabelas guardam linhas e colunas; chaves identificam registros e representam relações. Pratique `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `JOIN`, agregação e transações com dados de laboratório.

Este esquema aceita produtos com nome e preço não negativo:

    CREATE TABLE produtos (
      id INTEGER PRIMARY KEY,
      nome TEXT NOT NULL,
      preco NUMERIC(10, 2) CHECK (preco >= 0)
    );

    CREATE INDEX idx_produtos_nome ON produtos (nome);

A restrição `CHECK` impede gravar preço negativo mesmo se a entrada vier de outra parte da aplicação. O índice pode ajudar a busca por nome, mas ocupa espaço e torna gravações mais caras. Analise o plano de consulta e o volume antes de adicionar índices; um índice para cada coluna não é uma estratégia de desempenho.

Use transações para manter operações relacionadas consistentes. Parametrize consultas em vez de concatenar entrada de usuário. Isso reduz risco de injeção e deixa os valores separados da estrutura SQL.

## 4. Concorrência, geradores e algoritmos

`async/await` e `asyncio` coordenam tarefas de I/O que aguardam rede ou disco. Eles não aceleram automaticamente um cálculo intensivo de CPU. Um gerador produz valores sob demanda com `yield`, evitando manter a sequência inteira na memória.

    def numeros_pares(limite):
        for numero in range(limite):
            if numero % 2 == 0:
                yield numero

    print(list(numeros_pares(6)))  # [0, 2, 4]

A função produz 0, 2 e 4. Como valores são gerados durante a iteração, o resultado pode ser consumido sem montar uma lista completa. Estude busca linear, busca binária em dados ordenados e custo em termos de `n`.

Faça scraping somente quando permitido pelas condições do site e sem contornar autenticação ou limites. Quando possível, prefira uma API documentada.

## 5. Git e desenvolvimento colaborativo

Crie commits pequenos, descreva a mudança e revise as diferenças antes de enviar. O README deve informar pré-requisitos, execução, configurações fictícias e limitações. Não versione credenciais. Pull requests e revisões ajudam colegas a entender decisões antes de integrar o código.

## Prática guiada

Uma consulta filtra pedidos por cliente e ordena por data. Ela fica lenta depois que o volume aumenta.

### Resposta comentada

Confira o plano de execução, a seletividade do filtro, a cardinalidade, as estatísticas, a quantidade de linhas e o tipo de índice. Um índice composto pode ser candidato se corresponder ao padrão real de filtro e ordenação, mas meça leitura e escrita. Reescreva a consulta com base no plano, não em suposições.

## Projeto

Escreva um script que leia um CSV fictício de produtos, valide cabeçalhos e valores, calcule totais e gere um relatório. Descreva também um esquema PostgreSQL equivalente, uma consulta e como executar em ambiente virtual.

Como atividade opcional de I/O assíncrono, consuma uma API pública documentada. Respeite limites e termos; registre timeout e erros sem disparar muitas requisições. Faça commit do código e de um conjunto pequeno de dados sintéticos.

## Fontes

- [EBAC — Python, Linux, servidores, PostgreSQL, async, geradores e algoritmos](https://ebaconline.com.br/it-start)
- [Tutorial Python](https://docs.python.org/3/tutorial/)
- [PostgreSQL — tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [Gunicorn — documentação](https://docs.gunicorn.org/en/stable/)
- [Nginx — documentação](https://nginx.org/en/docs/)
- [GitHub Docs — iniciar um repositório](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## Próxima etapa

Use esses fundamentos em um serviço web com [[12 - Fase 2 - Full Stack Python - Django e APIs]].

---
