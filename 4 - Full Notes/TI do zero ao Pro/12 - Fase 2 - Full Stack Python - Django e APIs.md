
data: 09.12.2026
horário: 23:01
Tags: [[Estudo]], [[Programação]]

---

# Fase 2 — Full Stack Python: Django e APIs

## Resultado de aprendizagem

Nesta etapa, você separa dados, rotas, lógica e apresentação em um projeto Django; cria formulários e endpoints REST; protege o acesso e lida com chamadas síncronas ou assíncronas de forma explícita.

## 1. Django: projeto, modelo e migração

Django reúne recursos para aplicações web: rotas, views, templates, ORM, administração e validação. Um projeto contém configurações gerais; um app agrupa uma capacidade. Modelos descrevem dados persistidos. Migrações registram mudanças na estrutura do banco, mas precisam ser revisadas antes de aplicar em dados importantes.

Flask também aparece na grade como alternativa de framework Python. Compare o núcleo mais enxuto e extensível do Flask com os componentes integrados do Django. Neste percurso, implemente o projeto principal em Django e use a comparação para reconhecer decisões de arquitetura.

Um modelo simples descreve produto, preço e disponibilidade:

    from django.db import models

    class Produto(models.Model):
        nome = models.CharField(max_length=120)
        preco = models.DecimalField(max_digits=10, decimal_places=2)
        ativo = models.BooleanField(default=True)

Depois de alterar modelos, gere e revise migrações. Admin oferece interface de gestão interna; não é uma API pública pronta para qualquer pessoa. URLs encaminham caminhos para views. Views recebem requisições e devolvem respostas; templates podem renderizar HTML no servidor.

Formulários validam entrada e podem associar dados a modelos. A validação no navegador melhora a experiência, mas o servidor continua responsável por conferir os valores. Uma requisição pode vir de outro programa e pular sua interface.

## 2. ORM e testes de aplicação

O ORM transforma operações com objetos em consultas ao banco. Use filtros e relações deliberadamente; examine consultas quando o volume importar. Inclua restrições no banco para regras que precisam valer mesmo se outro serviço gravar os dados.

Fixtures e bancos isolados permitem testar sem tocar produção. Separe regras de negócio, persistência e apresentação. Um teste unitário pode verificar uma função de preço; um teste de integração verifica rota, serialização e banco de teste. Teste permissões para cada recurso, não apenas a página inicial.

## 3. Concorrência e HTTPX

Views síncronas são diretas para tarefas curtas. Código assíncrono pode ajudar quando várias chamadas externas aguardam I/O, mas o caminho chamado também precisa ser compatível. Evite misturar operações bloqueantes longas em uma view assíncrona sem avaliar o efeito.

WSGI é uma interface comum entre servidor e aplicações Python síncronas. Django também dá suporte a ASGI para fluxos assíncronos; escolha a implantação e consulte a documentação da versão usada. HTTPX realiza chamadas HTTP de modo síncrono ou assíncrono. Defina timeout, trate erros e não envie tokens para logs.

## 4. API REST com Django REST Framework

REST organiza recursos e operações sobre eles por HTTP. JSON é um formato, não uma regra de segurança. Um serializer valida e converte dados; uma view ou viewset define operações; um router pode gerar URLs; paginação limita resultados por resposta.

O serializer abaixo permite que a API converta campos definidos do modelo. Em seguida, um viewset associa essa representação a um conjunto de produtos e exige autenticação:

    from rest_framework import serializers, viewsets
    from rest_framework.permissions import IsAuthenticated
    from .models import Produto

    class ProdutoSerializer(serializers.ModelSerializer):
        class Meta:
            model = Produto
            fields = ["id", "nome", "preco", "ativo"]

    class ProdutoViewSet(viewsets.ModelViewSet):
        queryset = Produto.objects.filter(ativo=True)
        serializer_class = ProdutoSerializer
        permission_classes = [IsAuthenticated]

O exemplo não resolve sozinho autorização por objeto ou ação. Defina quais campos podem ser escritos, quais objetos cada usuário pode ler e quais operações cada perfil pode executar. Autenticação confirma identidade; autorização define acesso.

Antes de publicar, defina formato de erro, paginação, filtros, versionamento e limites de requisição quando pertinentes. Tokens devem ser protegidos e rotacionáveis. Em sessão web, proteja contra CSRF conforme o modo de autenticação e a configuração.

## Projeto — catálogo e pedidos

Crie catálogo de produtos e endpoint para pedidos fictícios. Defina entidades `Produto`, `Pedido` e `ItemPedido`, além de relacionamentos e restrições.

1. Documente rotas e exemplos JSON.
2. Valide estoque e entrada no servidor.
3. Limite os campos permitidos no serializer.
4. Configure paginação e autenticação adequadas ao exercício.
5. Teste em banco isolado e registre os resultados.
6. Descreva os modos síncrono e assíncrono considerados.
7. Desenhe a relação entre cliente, pedido, item e produto.

### Exercício e resposta

Um usuário altera o identificador na URL de `/pedidos/20` para `/pedidos/21` e vê outro pedido. Qual falha ocorreu?

**Resposta:** falha de autorização por objeto, também chamada de controle de acesso inseguro. A view deve restringir a busca aos recursos autorizados para aquela identidade. Esconder identificadores na interface não resolve. Inclua casos para pessoa proprietária, outra pessoa e usuário não autenticado.

## Fontes

- [EBAC — Django, ORM, views, formulários, WSGI, HTTPX e DRF](https://ebaconline.com.br/it-start)
- [Django 5.2 — documentação](https://docs.djangoproject.com/en/5.2/)
- [Flask — documentação oficial](https://flask.palletsprojects.com/)
- [Django REST Framework — documentação](https://www.django-rest-framework.org/)
- [HTTPX — documentação](https://www.python-httpx.org/)
- [PostgreSQL — tutorial](https://www.postgresql.org/docs/current/tutorial.html)

## Próxima etapa

Empacote e automatize a entrega em [[13 - Fase 2 - Full Stack Python - Docker e entrega]].

---
