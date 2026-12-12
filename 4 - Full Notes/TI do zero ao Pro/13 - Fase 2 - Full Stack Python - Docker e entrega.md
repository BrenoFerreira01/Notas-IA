
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Python: Docker e entrega

## Resultado de aprendizagem

Nesta etapa, você empacota uma aplicação Django para execução repetível, valida banco e migrações, configura integração contínua e explica o que ainda seria necessário para operar uma aplicação pública.

## 1. Imagens e contêineres

Uma imagem reúne camadas do sistema e dependências; um contêiner é uma instância dessa imagem em execução. O Dockerfile descreve como construir a imagem. Volumes mantêm dados fora da camada efêmera do contêiner; redes conectam serviços. `EXPOSE` documenta uma porta, mas não a publica por si só.

Leia este Dockerfile linha a linha:

    FROM python:3.12-slim
    WORKDIR /app
    COPY requirements.txt .
    RUN pip install --no-cache-dir -r requirements.txt
    COPY . .
    CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]

`FROM` escolhe uma base, `WORKDIR` define o diretório de trabalho, `COPY` leva arquivos para a imagem e `RUN` instala dependências. `CMD` inicia o servidor. Este comando é didático para desenvolvimento; `runserver` não é o servidor recomendado para produção.

Uma imagem de produção precisa de versão de base controlada, usuário com menor privilégio, arquivos estáticos, configuração segura, migrações planejadas, servidor adequado e monitoramento. Não copie um arquivo `.env` com segredo para dentro da imagem.

Como o Dockerfile usa `COPY . .`, exclua credenciais e arquivos locais do contexto de build com `.dockerignore`:

    **/.env
    **/.env.*
    .venv/
    **/.venv/
    __pycache__/
    **/__pycache__/
    *.py[cod]
    .git/

Mantenha `.env.example` apenas como referência sem credenciais e injete configuração no ambiente de execução. O Docker ignora os caminhos listados durante o build, então `COPY . .` não leva esses arquivos para a imagem.

## 2. Pipeline de CI/CD

Um fluxo de integração contínua costuma baixar o código, preparar o ambiente, instalar dependências fixadas, rodar checagens, executar testes com banco isolado, construir imagem e guardar o artefato. A publicação em produção precisa de controles e plano de rollback.

GitHub Actions, CircleCI e Jenkins automatizam etapas semelhantes, mas sintaxe, permissões e relatórios variam. Compare um pipeline que faz as mesmas verificações. Separe configuração de código para mover entre ambientes; guarde segredos no cofre de CI, use permissões mínimas e revise logs.

Um pipeline verde mostra que as etapas configuradas passaram. Ele não substitui monitoramento ou aprovação de mudança quando o contexto exige.

## 3. SQL aplicado ao produto

Modele cliente, produto, pedido e item com chaves e restrições. DDL descreve objetos como tabelas e índices; DML insere, altera, remove e consulta registros. Agregações respondem perguntas como receita por período. Transações protegem operações relacionadas.

Uma restrição de unicidade pode impedir duplicação de identificador do pedido. Chaves estrangeiras mantêm integridade entre tabelas. Índices apoiam consultas selecionadas, mas têm custo de escrita e armazenamento. Desenhe um diagrama de entidade-relacionamento e revise a granularidade antes de criar as tabelas.

## Projeto final — aplicação de livraria

Implemente catálogo, busca, carrinho e pedido com Django. Use [[10 - Fase 2 - Base web compartilhada]] como referência para a interface. Para mostrar como a aplicação pode ser reproduzida, entregue:

1. instalação e execução local;
2. esquema de dados e decisões de API;
3. validação, autorização, erros e evidências de teste;
4. construção da imagem e configuração de rede;
5. pipeline executado e artefatos gerados;
6. lacunas de produção, como backups, observabilidade, atualizações, privacidade e recuperação.

### Exercício e gabarito

Um contêiner é removido e os pedidos desaparecem. O que faltou?

**Gabarito:** persistência fora da camada efêmera, como volume ou serviço de banco adequado, além de backup e procedimento de restauração. Volume não é backup por si só. Documente retenção e teste a recuperação em ambiente seguro.

## Próximas etapas

Antes de publicar, avalie operação e segurança. Não exponha uma demonstração com dados reais ou credenciais. Registre o que precisa ser revisto conforme as versões e o provedor escolhidos.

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

---
