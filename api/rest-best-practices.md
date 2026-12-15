# REST API — Boas Práticas

Convenções que evitam retrabalho em APIs HTTP.

## Recursos e rotas

```http
GET    /users            lista
POST   /users            cria
GET    /users/{id}       detalhe
PUT    /users/{id}       substitui
PATCH  /users/{id}       atualiza parcial
DELETE /users/{id}       remove
GET    /users/{id}/posts sub-recurso
```

- Substantivos no plural, sem verbos na rota (`/getUsers` ❌).
- Minúsculas com hífen: `/order-items`, não `/orderItems`.

## Status codes que importam

| Código | Uso                                         |
| ------ | ------------------------------------------- |
| 200    | OK                                          |
| 201    | Criado (retorne `Location` do novo recurso) |
| 204    | Sem conteúdo (DELETE, PUT sem corpo)        |
| 400    | Requisição inválida                         |
| 401    | Não autenticado                             |
| 403    | Autenticado, sem permissão                  |
| 404    | Não encontrado                              |
| 409    | Conflito (ex.: e-mail já existe)            |
| 422    | Validação de campos falhou                  |
| 429    | Rate limit (retorne `Retry-After`)          |
| 500    | Erro do servidor (sem vazar stack trace)    |

## Paginação, filtro e ordenação

```http
GET /users?page=2&per_page=50
GET /users?status=active&sort=-created_at
```

Resposta com metadados:

```json
{
  "data": [{ "id": 1, "name": "Ana" }],
  "meta": { "page": 2, "per_page": 50, "total": 137 }
}
```

Para listas grandes e que mudam rápido, prefira cursor: `?cursor=abc&limit=50`.

## Erros consistentes

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "E-mail inválido",
    "fields": { "email": ["formato inválido"] }
  }
}
```

## Versionamento e compatibilidade

- Versione na rota (`/v1/users`) ou no header; nunca quebre contrato sem versão nova.
- Adicionar campo é compatível; remover/renomear não é.
- Deprecie com header `Deprecation` e prazo anunciado.

## Segurança e robustez

- HTTPS sempre; autenticação com Bearer token ou OAuth2.
- Idempotência em POST sensível: header `Idempotency-Key`.
- Rate limiting por cliente, com headers `X-RateLimit-*`.
- Valide entrada no servidor; nunca confie no cliente.
- Logs com `request_id` correlacionando cliente e servidor.
