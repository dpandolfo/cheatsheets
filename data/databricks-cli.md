# Databricks CLI — Cheatsheet

Referência rápida da CLI atual do Databricks (binário único em Go; a antiga
`databricks-cli` em Python está depreciada).

## Instalação

```bash
brew install databricks/tap/databricks   # macOS/Linux
winget install Databricks.DatabricksCLI # Windows
databricks --version
```

## Autenticação e perfis

```bash
# Login interativo (OAuth U2M, recomendado)
databricks auth login --host https://<workspace>.cloud.databricks.com
databricks auth login --host https://<workspace>.azuredatabricks.net   # Azure

# Conta (account-level)
databricks auth login --host https://accounts.cloud.databricks.com --account-id <id>

databricks auth profiles            # lista perfis
databricks auth describe -p prod    # detalha um perfil
databricks current-user me          # smoke test: quem sou eu?
databricks --profile prod jobs list # usa um perfil específico
```

> Automação/CI: use service principal com OAuth M2M (`client_id`/`client_secret`
> no perfil), não token pessoal de longa duração.

## Clusters

```bash
databricks clusters list
databricks clusters get <cluster-id>
databricks clusters start <cluster-id>
databricks clusters restart <cluster-id>
databricks clusters delete <cluster-id>
databricks clusters create --json @cluster.json
databricks clusters events --cluster-id <cluster-id>
```

## Jobs e runs

```bash
databricks jobs list
databricks jobs get <job-id>
databricks jobs run-now <job-id>
databricks jobs list-runs --job-id <job-id>
databricks jobs get-run <run-id>
databricks jobs cancel-run <run-id>
databricks jobs create --json @job.json
```

## Workspace e arquivos

```bash
databricks workspace list /
databricks workspace export /Users/<user>/notebook --format SOURCE
databricks workspace import /Users/<user>/notebook --file ./notebook.py --language PYTHON

# Volumes do Unity Catalog / DBFS
databricks fs ls dbfs:/Volumes/<catalogo>/<schema>/<volume>
databricks fs cp ./arquivo.csv dbfs:/Volumes/<catalogo>/<schema>/<volume>/arquivo.csv
databricks fs cat dbfs:/Volumes/<catalogo>/<schema>/<volume>/arquivo.csv
```

## Unity Catalog

```bash
databricks catalogs list
databricks schemas list <catalogo>
databricks tables list <catalogo> <schema>
databricks volumes list <catalogo> <schema>
```

## Secrets

```bash
databricks secrets list-scopes
databricks secrets list <scope>
databricks secrets put-secret <scope> <chave> --string-value "<valor>"
```

## Asset Bundles (CI/CD)

```bash
databricks bundle init
databricks bundle validate -t prod
databricks bundle deploy -t prod
databricks bundle run <job> -t prod
databricks bundle destroy -t prod
```

## Dicas

- Saída em JSON pra scripts: `--output json | jq`
- Entrada em JSON: `--json @arquivo.json`
- Ajuda por grupo: `databricks help jobs`, `databricks help clusters create`
- Chamada REST direta quando faltar comando: `databricks api get /api/2.0/clusters/list`
- Docs oficiais: [docs.databricks.com/dev-tools/cli](https://docs.databricks.com/dev-tools/cli)
