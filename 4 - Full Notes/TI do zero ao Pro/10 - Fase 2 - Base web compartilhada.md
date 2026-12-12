
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — base web compartilhada

> [!tip] Para quem é esta nota
> Faça esta base se escolher Full Stack Python ou Full Stack Java. Os princípios de web também ajudam em QA e dados, mas as atividades avançadas dessas rotas continuam opcionais.

## Resultado de aprendizagem

Nesta etapa, você constrói uma interface simples e acompanha como o navegador conversa com serviços. Também vai reconhecer decisões de acessibilidade, qualidade e publicação que fazem parte do desenvolvimento web.

![[TI do zero ao Pro - Comunicação cliente-servidor.svg]]

## 1. Como a Web conversa

Imagine que você abriu o catálogo de uma loja. O navegador precisa pedir a página e os dados dos produtos; um servidor recebe o pedido e devolve uma resposta. Esse ciclo é uma troca de mensagens, não uma conexão direta entre a tela e o banco.

Uma requisição HTTP tem método, caminho, cabeçalhos e, quando necessário, um corpo. A resposta tem status, cabeçalhos e uma representação do resultado. HTTPS protege a comunicação em trânsito, mas não corrige autorização ou validação incorretas no servidor.

Os métodos costumam indicar a intenção: `GET` consulta; `POST` cria ou aciona; `PUT` substitui; `PATCH` altera parcialmente; `DELETE` remove. Códigos 2xx geralmente indicam sucesso, 4xx problema na requisição ou permissão, e 5xx falha no servidor. O contrato da API determina o comportamento real.

Quando a resposta chega, o navegador pode apresentar os dados, uma mensagem de erro ou um estado de espera. A equipe deve definir todos esses estados. Um botão sem resposta deixa a pessoa sem saber se o clique foi registrado.

## 2. HTML, CSS e acessibilidade

HTML descreve estrutura e significado. Use títulos em ordem hierárquica, links para navegação, botões para ações e rótulos associados aos campos.

CSS controla apresentação e layout. Flexbox organiza elementos em uma dimensão; Grid ajuda a compor linhas e colunas. Unidades flexíveis e larguras variadas ajudam o conteúdo a se adaptar.

Responsividade não é apenas diminuir o tamanho. Navegação, texto e controles precisam funcionar em telas pequenas.

BEM nomeia blocos, elementos e modificadores CSS. Sass acrescenta recursos de pré-processamento. Bootstrap e Tailwind oferecem convenções e utilitários; ambos pedem consistência da equipe.

Comece acessibilidade com HTML semântico, rótulos, foco visível, teclado, contraste, texto alternativo e mensagens de erro ligadas ao controle. Não dependa apenas de cor para indicar estado. Validação automática ajuda, mas complemente com teclado e leitor de tela.

## 3. JavaScript e APIs do navegador

JavaScript responde a eventos, manipula dados e consome APIs com Fetch. Para ler o exemplo, siga a ordem: iniciar a requisição, verificar se a resposta foi bem-sucedida e converter o corpo em JSON.

    async function buscarProdutos() {
      const resposta = await fetch("/api/produtos");
      if (!resposta.ok) {
        throw new Error("Não foi possível carregar produtos");
      }
      return resposta.json();
    }

`await` aguarda cada etapa assíncrona sem bloquear a forma de ler o fluxo. `resposta.ok` evita tratar uma resposta de erro como uma lista válida. A interface que chama essa função ainda precisa lidar com a exceção e apresentar uma mensagem útil.

Faça explícitos os estados de carregamento, erro e sucesso. Valide no servidor também: qualquer cliente pode enviar uma requisição sem passar pela sua interface. Nunca insira conteúdo não confiável diretamente em HTML e não coloque segredos do servidor no JavaScript entregue ao navegador.

## 4. Git, pacotes e colaboração

Git registra mudanças locais; o repositório remoto facilita colaboração e revisão. Trabalhe em alterações pequenas, explique a intenção no commit e confira o resultado ao resolver conflitos.

NPM e Yarn instalam e organizam dependências JavaScript. Trave versões de forma reproduzível e revise a origem, a licença e a manutenção dos pacotes. Uma dependência entra no projeto e também passa a fazer parte do que a equipe precisa atualizar.

## 5. React, Next.js e estado

React monta interfaces com componentes. Props levam informações para um componente; estado guarda valores que mudam durante o uso. Hooks como `useState` declaram estado em componentes funcionais. Context pode compartilhar dados num escopo maior; Redux Toolkit é uma opção para estado mais amplo e coordenado, mas não é obrigatório em toda aplicação.

No exemplo, o contador começa em zero. Cada clique chama o atualizador e a interface mostra a nova quantidade:

    import { useState } from "react";

    function Contador() {
      const [quantidade, setQuantidade] = useState(0);
      return (
        <button onClick={() => setQuantidade(quantidade + 1)}>
          Itens: {quantidade}
        </button>
      );
    }

Next.js adiciona convenções e recursos para aplicações React. No App Router, pastas definem segmentos de rota e `page` define uma página. Componentes do servidor são o padrão nessa arquitetura. Marque um componente com `use client` quando precisar de estado, interação ou APIs do navegador; minimize essa fronteira para reduzir trabalho no cliente.

Um componente reutilizável deve refletir um propósito. Não fragmente a interface sem benefício. Styled Components e Emotion são bibliotecas de estilo presentes em projetos e na grade.

A grade também cita Recoil, mas o repositório oficial foi arquivado em 1º de janeiro de 2025. Estude-o como referência histórica e avalie manutenção antes de escolher dependências novas. O conceito de estado compartilhado continua útil mesmo quando a ferramenta muda.

## 6. Teste e qualidade de código

Lint identifica padrões problemáticos; um formatador padroniza o estilo. Testes unitários isolam funções; testes de integração verificam colaboração entre módulos; testes de interface percorrem jornadas.

Um teste deve capturar comportamento importante e explicar a falha quando algo muda. Prefira verificar o que a pessoa consegue fazer. Testar um detalhe interno que pode mudar sem alterar a experiência torna a suíte mais frágil.

## 7. Cloud, DevOps, PWA e arquitetura

Cloud oferece recursos computacionais sob demanda, com diferenças de disponibilidade, custo, região e responsabilidade. DevOps organiza colaboração e automatiza build, testes e entrega. Um pipeline não deve exibir segredos nos logs.

PWA usa recursos do navegador, manifesto e service worker para oferecer instalação e alguma capacidade offline. Faça cache somente do que pode ser armazenado com segurança e desenhe um estado offline compreensível.

Otimize depois de medir: tamanho de recursos, tempo de resposta, métricas de navegação e gargalos. Micro frontends permitem que equipes entreguem partes independentes da interface; também aumentam coordenação, integração e custo de execução. Não são uma solução automática para todo monólito.

## Exercício e resposta

O botão “Enviar pedido” fica sem resposta depois do clique. Quando a rede volta, aparecem dois pedidos. Pense em três camadas: a experiência na tela, o comportamento da chamada e a regra da API.

**Resposta:** mostre o estado de envio e controle novos cliques; trate timeout e erro com uma mensagem clara; torne a operação idempotente ou use uma chave de idempotência conforme o contrato. A interface ajuda, mas a API precisa impedir duplicidade. Registre um teste com conexão instável.

## Mini projeto

Crie uma página de catálogo responsiva com título semântico, cartões acessíveis, formulário de quantidade, estados de carregamento e erro e uma chamada a uma API pública de demonstração ou a um JSON fictício local. Publique o código e descreva como testou teclado, telas e falhas de rede. Esta base pode ser conectada às trilhas Python ou Java.

## Fontes

- [EBAC — Front-end, React, Next.js, testes, cloud e DevOps](https://ebaconline.com.br/it-start)
- [MDN — currículo de desenvolvimento web](https://developer.mozilla.org/en-US/docs/Learn_web_development)
- [MDN — JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [React — aprender](https://react.dev/learn)
- [Next.js — App Router](https://nextjs.org/docs/app)
- [Sass — guia](https://sass-lang.com/guide/)
- [Bootstrap — documentação](https://getbootstrap.com/docs/5.3/)
- [Tailwind CSS — documentação](https://tailwindcss.com/docs)
- [Redux Toolkit — introdução](https://redux-toolkit.js.org/introduction/getting-started)
- [Styled Components — documentação](https://styled-components.com/docs)
- [Emotion — introdução](https://emotion.sh/docs/introduction)
- [Recoil — repositório oficial arquivado](https://github.com/facebookexperimental/Recoil)
- [npm — documentação](https://docs.npmjs.com/)
- [Yarn — getting started](https://yarnpkg.com/getting-started)
- [GitHub Actions — conceitos](https://docs.github.com/en/actions/get-started/understand-github-actions)

## Navegação

- [[11 - Fase 2 - Full Stack Python - Python e ambiente]]
- [[14 - Fase 2 - Full Stack Java - Java e orientação a objetos]]
- [[00 - Comece aqui]]

---
