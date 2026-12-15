# Azure CLI — Cheatsheet

Referência rápida dos comandos mais usados no dia a dia com Azure.

## Login e conta

```bash
az login
az account list --output table
az account set --subscription "<nome-ou-id>"
az account show
```

## Resource Groups

```bash
az group list --output table
az group create --name <rg> --location brazilsouth
az group delete --name <rg> --yes --no-wait
```

## Virtual Machines

```bash
az vm list --output table
az vm list -g <rg> --show-details --output table
az vm start -g <rg> -n <vm>
az vm stop -g <rg> -n <vm>
az vm deallocate -g <rg> -n <vm>   # para de cobrar compute
az vm restart -g <rg> -n <vm>
```

## Storage Accounts

```bash
az storage account list --output table
az storage account show -g <rg> -n <conta>
az storage container list --account-name <conta> --auth-mode login
az storage blob list --account-name <conta> -c <container> --auth-mode login --output table
az storage blob upload --account-name <conta> -c <container> -f <arquivo> --auth-mode login
az storage blob download --account-name <conta> -c <container> -n <blob> -f <destino> --auth-mode login
```

## AKS (Kubernetes)

```bash
az aks list --output table
az aks get-credentials -g <rg> -n <cluster>
az aks nodepool list -g <rg> --cluster-name <cluster> --output table
az aks scale -g <rg> -n <cluster> --node-count 3
```

## Key Vault

```bash
az keyvault list --output table
az keyvault secret list --vault-name <vault> --output table
az keyvault secret show --vault-name <vault> --name <segredo> --query value -o tsv
```

## Monitoramento e diagnóstico

```bash
# Status de saúde dos recursos
az resource list -g <rg> --output table
az monitor activity-log list -g <rg> --max-events 20 --output table

# Logs de uma VM/App
az monitor log-analytics query --workspace <id> --analytics-query "AzureActivity | take 10"
```

## Dicas

- `--output table` deixa quase tudo legível; `-o json` para scripts.
- `--query` usa JMESPath: `az vm list --query "[].{nome:name, rg:resourceGroup}" -o table`
- Antes de deletar qualquer coisa, rode com `--what-if` quando o comando suportar.
- Status oficial de incidentes: [azure.status.microsoft](https://azure.status.microsoft/)
