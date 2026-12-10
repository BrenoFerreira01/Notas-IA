
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Python: Django e APIs

## Resultado de aprendizagem

Separar dados, rotas, lógica e representação em um projeto Django; criar formulários e endpoints REST; proteger o acesso e lidar com chamadas síncronas ou assíncronas de forma explícita.

## 1. Django: projeto, modelo e migração

Django agrupa funcionalidades para aplicações web: URL routing, views, templates, ORM, administração e validação. Um projeto contém configurações gerais; um app agrupa uma capacidade. Modelos descrevem dados persistidos. Migrações versionam mudanças na estrutura do banco, mas precisam ser revisadas antes de aplicar em dados importantes.

Flask também aparece na grade como alternativa de framework Python. Compare a abordagem de um núcleo mais enxuto e extensível com os componentes integrados do Django; para este percurso, implemente o projeto principal em Django e use a comparação para reconhecer decisões de arquitetura.

Exemplo didático de modelo:

    from django.db import models

    class Produto(models.Model):
        nome = models.CharField(max_length=120)
        preco = models.DecimalField(max_digits=10, decimal_places=2)
        ativo = models.BooleanField(default=True)

    # Depois de alterar modelos, gere e revise as migrações do projeto.

Admin é uma interface de gestão interna, não uma API pública pronta para qualquer usuário. Views recebem requisições e devolvem respostas; URLs encaminham caminhos para views. Templates renderizam HTML no servidor. Formulários validam entrada e podem associar dados a modelos. Validação no navegador melhora experiência, mas o servidor continua responsável por validar.

## 2. ORM e testes de aplicação

ORM transforma operações de objetos em consultas de banco. Use filtros e relações deliberadamente; observe consultas geradas quando o volume importa. Inclua restrições no banco para regras que precisam valer mesmo quando outra aplicação grava os dados. Fixtures e bancos isolados permitem testar sem tocar produção.

Separe funções para regra de negócio, persistência e apresentação. Um teste de integração pode validar rota, serialização e banco de teste; um teste unitário pode verificar uma função de preço. Teste permissões para cada recurso, não só a página inicial.

## 3. Concorrência e HTTPX

Views síncronas são simples quando a tarefa é curta. Código assíncrono pode ajudar quando várias chamadas externas aguardam I/O, mas exige que o caminho chamado seja compatível. Não misture blocos bloqueantes longos numa view assíncrona sem avaliar efeito.

WSGI é uma interface comum de servidor para aplicações Python síncronas. Django também tem suporte a ASGI para fluxos assíncronos; escolha a implantação e revise a documentação da versão utilizada. HTTPX pode realizar chamadas HTTP com cliente síncrono ou assíncrono. Defina timeout, trate erros e não envie tokens para logs.

## 4. API REST com Django REST Framework

REST organiza recursos e operações sobre eles por HTTP. JSON é um formato de representação, não uma regra de segurança. Um serializer valida e converte dados; uma view ou viewset define operações; um router pode gerar URLs; paginação limita a quantidade de resultados por resposta. A configuração de autenticação não substitui autorização por objeto e por ação.

Exemplo conceitual de serializer:

    from rest_framework import serializers
    from .models import Produto

    class ProdutoSerializer(serializers.ModelSerializer):
        class Meta:
            model = Produto
            fields = ["id", "nome", "preco", "ativo"]

    from rest_framework import viewsets
    from rest_framework.permissions import IsAuthenticated

    class ProdutoViewSet(viewsets.ModelViewSet):
        queryset = Produto.objects.filter(ativo=True)
        serializer_class = ProdutoSerializer
        permission_classes = [IsAuthenticated]

    # Registre o viewset em um router e inclua as URLs no projeto.

Antes de publicar, defina campos graváveis, filtro por usuário, rate limits quando pertinentes, formato de erro, política de paginação e versionamento. Tokens devem ser protegidos e rotacionáveis. Em sessão web, proteja contra CSRF conforme o modo de autenticação e configuração.

## Projeto — catálogo e pedidos

Crie um catálogo de produtos e um endpoint para pedidos fictícios. Defina entidades produto, pedido e item de pedido, relacionamentos e restrições. Entregue:

- rotas documentadas e exemplos JSON;
- formulários e validação de estoque;
- serializer com campos explicitamente permitidos;
- paginação e autenticação adequadas ao exercício;
- testes em banco isolado;
- descrição dos modos síncrono e assíncrono considerados;
- diagrama simples da relação entre cliente, pedido, item e produto.

### Exercício e resposta

Um usuário altera o identificador na URL de /pedidos/20 para /pedidos/21 e vê outro pedido. Qual é o defeito?

**Resposta:** falha de autorização por objeto (controle de acesso inseguro). A view deve restringir a consulta aos recursos autorizados para aquela identidade; esconder identificadores na interface não resolve. Acrescente cenário para dono, outro usuário e usuário não autenticado.

## Fontes

- [EBAC — Django, ORM, views, formulários, WSGI, HTTPX e DRF](https://ebaconline.com.br/it-start)
- [Django 5.2 — documentação](https://docs.djangoproject.com/en/5.2/)
- [Flask — documentação oficial](https://flask.palletsprojects.com/)
- [Django REST Framework — documentação](https://www.django-rest-framework.org/)
- [HTTPX — documentação](https://www.python-httpx.org/)
- [PostgreSQL — tutorial](https://www.postgresql.org/docs/current/tutorial.html)

## Próxima etapa

Empacote e automatize a entrega em [[13 - Fase 2 - Full Stack Python - Docker e entrega]].
