# CI/CD — GitHub Actions & GitLab CI

Pipelines mínimos e funcionais para testar e publicar.

## GitHub Actions

`.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm run build
```

Deploy manual com aprovação (environment protegido):

```yaml
  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - run: ./deploy.sh
        env:
          TOKEN: ${{ secrets.DEPLOY_TOKEN }}
```

Comandos úteis:

```bash
gh run list
gh run watch
gh workflow run ci.yml
gh secret set DEPLOY_TOKEN
```

## GitLab CI

`.gitlab-ci.yml`:

```yaml
stages: [test, build, deploy]

test:
  stage: test
  image: node:22
  script:
    - npm ci
    - npm test
  cache:
    key: $CI_COMMIT_REF_SLUG
    paths: [node_modules/]

build:
  stage: build
  script: npm run build
  artifacts:
    paths: [dist/]
    expire_in: 1 week

deploy:
  stage: deploy
  script: ./deploy.sh
  environment: production
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

## Boas práticas

- Pipeline rápido: cache de dependências e testes paralelos (`matrix` no Actions).
- Segredos só no cofre da plataforma; nunca no YAML nem em log.
- Deploy de produção com aprovação manual ou environment protegido.
- Mesma imagem/artefato de staging para produção: promova, não recompile.
- Falha de pipeline na main é prioridade máxima: main sempre verde.
