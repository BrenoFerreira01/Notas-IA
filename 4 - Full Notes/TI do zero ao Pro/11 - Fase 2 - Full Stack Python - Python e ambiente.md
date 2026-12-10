
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Python: Python e ambiente

## Resultado de aprendizagem

Escrever scripts Python organizados, preparar um ambiente de desenvolvimento Linux, consultar PostgreSQL e entender o caminho entre a aplicação e o servidor web.

## 1. Python do zero

Python usa indentação para delimitar blocos. Pratique variáveis, strings, números, booleanos, listas, tuplas, conjuntos, dicionários, operadores, condicionais e loops. Funções recebem parâmetros e devolvem resultados; módulos e pacotes agrupam código reutilizável.

    def preco_com_desconto(preco: float, percentual: float) -> float:
        if preco < 0 or not 0 <= percentual <= 100:
            raise ValueError("valores fora da regra do exercício")
        return preco * (1 - percentual / 100)

Leia e escreva arquivos com contexto para que sejam fechados corretamente. Trate erros esperados com exceções específicas. Use classes quando estado e comportamento relacionados precisarem ser agrupados; para operações simples, funções explícitas costumam ser mais diretas. Programação funcional usa funções sem efeitos colaterais quando isso facilita raciocínio; não precisa ser aplicada a tudo.

Um ambiente virtual isola dependências por projeto. Guarde as instruções para recriar o ambiente, mas não inclua o diretório virtual nem segredos no repositório. O [Tutorial oficial Python](https://docs.python.org/3/tutorial/) presume noções básicas de programação; use a Fase 1 antes dele se for seu primeiro contato com algoritmos.

## 2. Linux e servidor

No terminal, navegue por diretórios, liste arquivos, leia logs e use permissões com atenção. Uma máquina virtual permite praticar sem alterar o sistema principal. Aprenda variáveis de ambiente, processos, portas e logs; não execute comandos copiados sem compreender o alvo.

Uma aplicação pode ser executada por um servidor de aplicação e receber tráfego por um proxy reverso. Gunicorn é um servidor WSGI comum em aplicações Python síncronas; Nginx pode atuar como proxy e servir arquivos estáticos, conforme a arquitetura. Produção requer configuração de TLS, logs, atualizações, backups e gestão de segredo; uma página de demonstração não cobre tudo isso.

## 3. PostgreSQL, SQL e desempenho

Relacionalmente, tabelas possuem linhas e colunas; chaves identificam e relacionam registros. Pratique SELECT, INSERT, UPDATE, DELETE, JOIN, agregação e transações com dados de laboratório.

Índices podem reduzir leituras em consultas seletivas, mas ocupam armazenamento e tornam gravações mais caras. Analise plano de consulta e volume antes de mudar índices. Um índice sobre cada coluna não é estratégia de desempenho.

    CREATE TABLE produtos (
      id INTEGER PRIMARY KEY,
      nome TEXT NOT NULL,
      preco NUMERIC(10, 2) CHECK (preco >= 0)
    );

    CREATE INDEX idx_produtos_nome ON produtos (nome);

Use transações para manter operações relacionadas consistentes. Parametrize consultas em vez de concatenar entrada do usuário.

## 4. Concorrência, geradores e algoritmos

async/await e asyncio permitem coordenar tarefas de I/O que aguardam rede ou disco. Eles não tornam automaticamente mais rápido um cálculo intensivo de CPU. Um gerador produz valores sob demanda com yield, reduzindo a necessidade de manter uma sequência completa na memória.

    def numeros_pares(limite):
        for numero in range(limite):
            if numero % 2 == 0:
                yield numero

Estude busca linear, busca binária em dados ordenados e custo em termos de n. Use testes para confirmar casos vazios, unitários, duplicados e limites nas atividades do curso. Faça scraping apenas quando permitido pelas condições do site e sem contornar autenticação ou limites; quando possível, use uma API documentada.

## 5. Git e desenvolvimento colaborativo

Crie commits pequenos, descreva a mudança e revise diferenças antes de enviar. README deve incluir pré-requisitos, execução, configurações fictícias e limitações. Não versione credenciais. Pull requests ou revisões ajudam colegas a enxergar decisões antes de integrar.

## Prática guiada

Uma consulta filtra pedidos por cliente e ordena por data. Ela fica lenta após o crescimento do volume.

### Resposta comentada

Confira plano de execução, seletividade do filtro, cardinalidade, estatísticas, quantidade de linhas e tipo do índice. Um índice composto pode ser candidato se corresponder ao padrão real de filtro/ordenação, mas deve ser medido em leitura e escrita. Reescreva a consulta apenas com evidência do plano.

## Projeto

Escreva um script que leia um CSV fictício de produtos, valide cabeçalhos e valores, calcule totais e gere um relatório. Como exercício opcional de I/O assíncrono, consuma uma API pública documentada com limites e termos respeitados; registre timeout e erros sem disparar muitas requisições. Adicione um esquema PostgreSQL equivalente, uma consulta documentada e uma descrição de como executar em ambiente virtual. Faça commit do código e de um conjunto de dados sintético pequeno.

## Fontes

- [EBAC — Python, Linux, servidores, PostgreSQL, async, geradores e algoritmos](https://ebaconline.com.br/it-start)
- [Tutorial Python](https://docs.python.org/3/tutorial/)
- [PostgreSQL — tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [Gunicorn — documentação](https://docs.gunicorn.org/en/stable/)
- [Nginx — documentação](https://nginx.org/en/docs/)
- [GitHub Docs — iniciar um repositório](https://docs.github.com/en/get-started/start-your-journey/creating-a-repository-for-your-project-on-github)

## Próxima etapa

Construa páginas e APIs com [[12 - Fase 2 - Full Stack Python - Django e APIs]].
