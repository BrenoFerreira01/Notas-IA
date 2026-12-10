
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Java: aplicações e sistemas

## Resultado de aprendizagem

Montar uma aplicação server-side, entender o papel do build e de servidores, publicar uma API de vendas de demonstração e avaliar quando uma arquitetura simples deixa de atender.

## 1. Maven, Gradle e build

Ferramentas de build resolvem dependências, organizam tarefas de compilação, teste e empacotamento. Maven usa um modelo declarativo em pom.xml; Gradle usa arquivos de build e plugins. Fixe versões conforme o projeto, revise dependências e mantenha a instrução de build documentada. Não copie versões antigas de tutorial sem conferir suporte.

## 2. Aplicações server-side e Spring Boot

Uma aplicação web pode gerar páginas no servidor ou responder JSON para um front-end separado. Servidor web recebe conexões e conteúdo; servidor de aplicação executa código e regras. Um monólito organiza capacidades num processo implantável único; é uma escolha válida para muitos sistemas.

Spring Boot simplifica o arranque de uma aplicação Spring e pode fornecer servidor integrado. Injeção por construtor torna a dependência explícita:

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

O código é ilustrativo; tipos de retorno, erros e autorização precisam ser definidos no contrato. Não exponha entidades internas sem revisar os campos. APIs devem ter validação, respostas consistentes, observabilidade e controle de acesso.

## 3. Microssserviços e desenho de sistemas

Microssserviços dividem capacidades em serviços implantáveis separadamente. Isso pode aumentar autonomia de times, mas adiciona rede, observabilidade distribuída, consistência, segurança, implantação e custo operacional. Um monólito modular pode ser uma etapa mais simples. Separe serviços com base em limites de domínio e necessidades comprovadas.

Ao desenhar, registre:

1. requisitos funcionais e não funcionais;
2. volume, latência, disponibilidade e consistência desejados;
3. componentes e fluxos de dados;
4. limites de falha e recuperação;
5. privacidade, autorização e observabilidade;
6. custos e trade-offs.

## 4. Algoritmos avançados

Arrays oferecem acesso por índice; árvores binárias organizam relações hierárquicas; árvore de busca pode permitir busca eficiente quando balanceada; heap mantém acesso eficiente a extremos prioritários; grafos representam conexões. O desempenho depende da estrutura e do padrão de uso.

Notação Big O descreve crescimento assintótico, não tempo exato. Busca linear percorre até n itens, O(n); busca binária em lista ordenada divide o intervalo aproximadamente ao meio, O(log n). Programação dinâmica armazena subresultados quando estados se repetem; modele estados, transições e caso-base. Exercite arrays, árvores binárias, árvores de busca, heaps e grafos antes de combinar estruturas em um problema maior.

### Algoritmo resolvido — busca binária

A entrada precisa estar ordenada em ordem crescente. Mantemos um intervalo possível e o cortamos pela metade a cada comparação:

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

Para [3, 8, 12, 20, 31, 44, 57], procurar 31 começa no índice 3 (20), passa ao intervalo direito, compara índice 5 (44), recua ao índice 4 e encontra 31. O método devolve 4. Uma lista vazia ou um alvo ausente devolve −1. O tempo no pior caso é O(log n) e o espaço adicional é O(1). Se a lista não estiver ordenada, a premissa não vale.

## Estudo de arquitetura resolvido — encurtador de URL

O serviço recebe uma URL longa e devolve um código curto. Para começar, suponha um único serviço, uma base relacional e volume moderado. Separe requisitos antes de escolher cache ou microsserviços:

| Parte | Primeira decisão | Trade-off a acompanhar |
|---|---|---|
| API | POST para criar e GET /{código} para redirecionar | contrato simples; proteger criação contra abuso |
| Registro | código único, destino, criação e expiração opcional | restrição única evita colisão silenciosa |
| Geração | gerar código candidato; tentar gravar; se houver colisão, gerar outro | contador é simples mas previsível; aleatório reduz previsibilidade mas precisa tratar colisão |
| Leitura | consultar o registro e devolver redirecionamento | leitura tende a ser frequente; medir latência e falhas |
| Cache | adicionar apenas quando medições mostrarem repetição e gargalo | melhora leituras populares, mas expiração e remoção precisam invalidar cópia |
| Proteção | aceitar apenas esquemas permitidos, limitar criação e registrar abuso | links externos podem ser usados para phishing; política e moderação fazem parte do produto |

Fluxo: validar a URL, gerar código, salvar sob restrição de unicidade e devolver o link curto. Na leitura, procurar o código, conferir expiração e responder com redirecionamento ou “não encontrado”. Trate remoção, privacidade de registros, falha de banco e destino malicioso. Uma base monolítica é mais fácil de operar no começo; distribuição só se justifica quando requisitos de escala, disponibilidade ou autonomia de equipe sustentarem esse custo.

**Exercício:** a equipe quer medir cliques por país. Antes de adicionar coleta, liste finalidade, dados realmente necessários, retenção, risco de identificação, acesso e impacto na latência. Uma resposta adequada pode começar com contagem agregada e período curto; a solução depende da necessidade e das regras de privacidade.

Para ampliar a prática, repita o roteiro para armazenamento de arquivos (como um drive), feed social, transmissão de vídeo, corridas sob demanda e corretagem de ações. Em cada caso, estime leituras e escritas, requisitos de disponibilidade, consistência, armazenamento, privacidade e recuperação. A meta é explicitar trade-offs, não copiar uma arquitetura famosa.

## Projeto final — API de vendas

Construa API com clientes, produtos, pedidos e itens; armazene em banco; valide regras de estoque; proteja operações; teste comportamentos críticos; documente execução, build, modelo, contrato e limites. Apresente uma decisão de design e explique uma alternativa que descartou.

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
