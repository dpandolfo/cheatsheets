# GraphQL — Cheatsheet

Queries, mutations e padrões essenciais.

## Query

```graphql
query GetUser($id: ID!) {
  user(id: $id) {
    id
    name
    email
    posts(first: 10, orderBy: CREATED_AT_DESC) {
      edges {
        node {
          id
          title
          publishedAt
        }
      }
      pageInfo {
        hasNextPage
        endCursor
      }
    }
  }
}
```

Variáveis:

```json
{ "id": "123" }
```

## Mutation

```graphql
mutation CreatePost($input: CreatePostInput!) {
  createPost(input: $input) {
    post {
      id
      title
    }
    errors {
      field
      message
    }
  }
}
```

## Fragments e aliases

```graphql
fragment UserFields on User {
  id
  name
  avatarUrl
}

query {
  me: viewer {
    ...UserFields
  }
  author: user(id: "42") {
    ...UserFields
  }
}
```

## Introspection (descobrir o schema)

```graphql
query {
  __schema {
    queryType {
      fields {
        name
      }
    }
    mutationType {
      fields {
        name
      }
    }
  }
}

query {
  __type(name: "User") {
    fields {
      name
      type {
        name
        kind
      }
    }
  }
}
```

## Chamada HTTP

```bash
curl -X POST https://api.exemplo.com/graphql \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"query":"query { viewer { login } }"}'
```

## Dicas

- Erros de negócio vão em `errors` com HTTP 200: sempre cheque o corpo.
- Paginação padrão de mercado: Relay connection (`edges/node/pageInfo`).
- Evite N+1 no servidor com DataLoader; no cliente, peça só os campos que usa.
- Mutations devem ser idempotentes quando possível (chave de idempotência no input).
- Persisted queries reduzem payload e permitem cache em CDN para queries públicas.
