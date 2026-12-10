
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Python: Docker e entrega

## Resultado de aprendizagem

Empacotar uma aplicação Django para execução repetível, validar banco e migrações, configurar uma integração contínua e explicar o que ainda seria necessário para operar uma aplicação pública.

## 1. Imagens e contêineres

Uma imagem reúne camadas de sistema e dependências; um contêiner é uma instância dessa imagem em execução. Um Dockerfile descreve como construir a imagem. Volumes mantêm dados fora da camada efêmera do contêiner; redes conectam serviços. A instrução EXPOSE documenta uma porta, mas não a publica por si só.

    FROM python:3.12-slim
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install --no-cache-dir -r requirements.txt
    COPY . .
    CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]

Este exemplo é didático para desenvolvimento. Uma imagem de produção precisa de versão de base controlada, usuário com menor privilégio, coleta de arquivos estáticos, configuração segura, migrações planejadas, servidor adequado e monitoramento. Não inclua arquivo .env com segredo dentro da imagem.

## 2. Pipeline de CI/CD

Um fluxo típico baixa o código, prepara ambiente, instala dependências fixadas, roda checagens, testes com banco isolado, constrói imagem e publica artefato. A publicação em produção deve ter controle e rollback. GitHub Actions, CircleCI ou Jenkins automatizam etapas semelhantes, mas a sintaxe e permissões variam.

Separar configuração de código facilita mover entre ambientes. Armazene segredos no cofre de CI, use permissões mínimas e revise logs. Um pipeline verde não substitui monitoramento ou aprovação de mudança quando exigida pelo contexto.

## 3. SQL aplicado ao produto

Modele cliente, produto, pedido e item com chaves e restrições. DDL descreve objetos, como tabelas e índices; DML insere, altera, remove e consulta registros. Agregações respondem perguntas como receita por período. Transações protegem operações relacionadas.

Uma restrição de unicidade pode impedir duplicar um identificador de pedido. Chaves estrangeiras mantêm integridade. Índices apoiam consultas selecionadas, com custo de escrita e armazenamento. Um diagrama de entidade-relacionamento ajuda a revisar o modelo antes da aplicação.

## Projeto final — aplicação de livraria

Implemente catálogo, busca, carrinho e pedido com Django. O curso pede integração front-end/back-end; use a nota [[10 - Fase 2 - Base web compartilhada]] como interface de referência. Para o produto demonstrável, documente:

1. instalação e execução local;
2. esquema de dados e decisões de API;
3. validação, autorização, erros e testes;
4. construção da imagem e configuração de rede;
5. pipeline executado e artefatos gerados;
6. lacunas de produção: backups, observabilidade, atualizações, privacidade e recuperação.

### Exercício e gabarito

Um contêiner é removido e os pedidos desaparecem. O que faltou?

**Gabarito:** persistência fora da camada efêmera, como volume ou serviço de banco adequado, além de backup e procedimento de restauração. Um volume não é backup por si só. Documente retenção e teste recuperação em ambiente seguro.

## Próximas etapas

Após concluir o projeto, avalie operação e segurança antes de publicar. Não exponha uma demonstração com dados reais ou credenciais. Anote o que precisa ser revisado conforme versões e provedor escolhidos.

## Fontes

- [EBAC — Docker, CI/CD e projeto Full Stack Python](https://ebaconline.com.br/it-start)
- [Docker — documentação](https://docs.docker.com/)
- [GitHub Actions — entender workflows](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [Django — implantação](https://docs.djangoproject.com/en/5.2/howto/deployment/)
- [PostgreSQL — tutorial SQL](https://www.postgresql.org/docs/current/tutorial.html)
- [Maven — guia para iniciantes, referência útil para comparação de pipelines](https://maven.apache.org/guides/getting-started/)

## Navegação

- [[10 - Fase 2 - Base web compartilhada]]
- [[12 - Fase 2 - Full Stack Python - Django e APIs]]
- [[00 - Comece aqui]]
