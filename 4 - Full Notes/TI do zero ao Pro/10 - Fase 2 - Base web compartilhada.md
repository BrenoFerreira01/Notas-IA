
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — base web compartilhada

> [!tip] Para quem é esta nota
> Faça esta base se escolher Full Stack Python ou Full Stack Java. Os princípios de web também ajudam quem seguir QA ou dados, mas as atividades avançadas das outras rotas continuam opcionais.

## Resultado de aprendizagem

Construir uma interface simples, entender como o navegador conversa com serviços e reconhecer as decisões de acessibilidade, qualidade e publicação que fazem parte do desenvolvimento web.

![[TI do zero ao Pro - Comunicação cliente-servidor.svg]]

## 1. Como a Web conversa

O navegador solicita um recurso a um servidor por HTTP. Uma requisição contém método, caminho, cabeçalhos e, quando necessário, corpo. A resposta tem status, cabeçalhos e representação. HTTPS protege a comunicação em trânsito, mas não corrige autorização ou validação falhas no servidor.

Métodos comuns incluem GET para obter, POST para criar/acionar, PUT para substituir, PATCH para alterar parcialmente e DELETE para remover. Códigos 2xx indicam sucesso, 4xx geralmente apontam problema na requisição ou permissão, e 5xx falha do lado do servidor. O contrato da API é que determina o comportamento real.

## 2. HTML, CSS e acessibilidade

HTML descreve a estrutura e o significado: títulos hierárquicos, links, formulários e botões devem refletir sua função. CSS define apresentação e layout. Use Flexbox para distribuir elementos em uma dimensão e Grid para composições em duas dimensões. Prefira unidades flexíveis e teste larguras variadas.

Responsividade não é só “encolher”: conteúdo, navegação e controles precisam funcionar em telas pequenas. BEM nomeia blocos, elementos e modificadores de CSS; Sass acrescenta recursos de pré-processamento. Bootstrap e Tailwind oferecem convenções e utilitários; ambos exigem que a equipe mantenha consistência.

Acessibilidade começa com HTML semântico, rótulos associados aos campos, foco visível, teclado, contraste, texto alternativo útil e mensagens de erro ligadas ao controle. Não dependa apenas de cor para indicar estado. O teste com leitor de tela e teclado complementa validação automática.

## 3. JavaScript e APIs do navegador

JavaScript responde a eventos, manipula dados e pode consumir APIs com Fetch. Entenda funções, objetos, arrays, módulos, classes e promises. Faça estados de carregamento, erro e sucesso explícitos; valide no servidor também.

    async function buscarProdutos() {
      const resposta = await fetch("/api/produtos");
      if (!resposta.ok) {
        throw new Error("Não foi possível carregar produtos");
      }
      return resposta.json();
    }

Nunca insira conteúdo não confiável diretamente em HTML. Não armazene segredos de servidor no JavaScript entregue ao navegador.

## 4. Git, pacotes e colaboração

Git registra alterações locais; um repositório remoto facilita colaboração e revisão. Trabalhe em mudanças pequenas, descreva a intenção no commit e resolva conflitos verificando o resultado. NPM e Yarn instalam e organizam dependências de JavaScript. Trave versões de modo reproduzível e revise a origem e a manutenção dos pacotes.

## 5. React, Next.js e estado

React monta interfaces a partir de componentes. Props levam informações para um componente; estado guarda dados que mudam durante o uso. Hooks como useState declaram estado em componentes funcionais; Context pode compartilhar dados de escopo maior. Redux Toolkit é uma opção para estado mais amplo e coordenado, mas não é obrigatório em toda aplicação.

    import { useState } from "react";

    function Contador() {
      const [quantidade, setQuantidade] = useState(0);
      return (
        <button onClick={() => setQuantidade(quantidade + 1)}>
          Itens: {quantidade}
        </button>
      );
    }

Next.js adiciona convenções e recursos para aplicações React. No App Router, pastas definem segmentos de rota e page define uma página. Componentes do servidor são o padrão nessa arquitetura; marque um componente com use client quando ele precisar de estado, interação ou APIs do navegador. Minimize essa fronteira para reduzir trabalho no cliente.

Componentes reutilizáveis devem refletir um propósito, não fragmentar a interface sem motivo. Bibliotecas de estilo como Styled Components e Emotion aparecem em projetos e na grade. A grade pública também cita Recoil, mas o repositório oficial foi arquivado em 1º de janeiro de 2025. Estude-o como referência histórica e avalie manutenção antes de escolher dependências novas. O conceito de estado compartilhado continua útil, mesmo quando a ferramenta muda.

## 6. Teste e qualidade de código

Lint identifica padrões problemáticos; formatador padroniza estilo. Testes unitários isolam funções; testes de integração verificam colaboração entre módulos; testes de interface percorrem jornadas. Um teste deve capturar comportamento importante e falhar de modo útil quando ele muda. Evite testar implementação interna que pode mudar sem mudar a experiência.

## 7. Cloud, DevOps, PWA e arquitetura

Cloud oferece recursos computacionais sob demanda, com diferenças de disponibilidade, custo, região e responsabilidade. DevOps organiza colaboração e automatiza build, testes e entrega. Pipeline não deve expor segredos em logs.

PWA usa recursos de navegador, manifesto e service worker para oferecer instalação e alguma capacidade offline. Faça cache apenas do que pode ser armazenado com segurança e desenhe um estado offline compreensível.

Otimização deve partir de medição: tamanho dos recursos, tempo de resposta, métricas de navegação e gargalos reais. Micro frontends permitem equipes entregarem partes independentes da interface; aumentam coordenação, integração e custo de runtime, então não são solução automática para qualquer monólito.

## Exercício e resposta

O botão “Enviar pedido” fica sem resposta depois do clique e, quando a rede volta, aparecem dois pedidos. Cite três medidas.

**Resposta:** mostrar estado de envio e desabilitar ou controlar o botão; tratar timeouts e erros; tornar a operação idempotente ou usar chave de idempotência conforme o contrato. A interface ajuda, mas a API precisa impedir duplicidade. Registre um teste com conexão instável.

## Mini projeto

Crie uma página de catálogo responsiva com título semântico, cartões acessíveis, formulário de quantidade, estados de carregamento/erro e uma chamada a uma API pública de demonstração ou a um JSON fictício local. Publique o código e descreva teclado, telas testadas e limitações. Esta base pode ser conectada às trilhas Python ou Java.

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
