# AWS Lambda — Cheatsheet

Comandos essenciais da AWS CLI para funções Lambda.

## Listar e inspecionar

```bash
aws lambda list-functions --output table
aws lambda get-function --function-name <funcao>
aws lambda get-function-configuration --function-name <funcao>
aws lambda list-versions-by-function --function-name <funcao>
aws lambda list-aliases --function-name <funcao>
```

## Criar e atualizar

```bash
# Empacotar código Python/Node
zip -r function.zip .

aws lambda create-function \
  --function-name <funcao> \
  --runtime python3.13 \
  --role arn:aws:iam::<conta>:role/<role> \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip

aws lambda update-function-code \
  --function-name <funcao> \
  --zip-file fileb://function.zip

aws lambda update-function-configuration \
  --function-name <funcao> \
  --memory-size 512 --timeout 30 \
  --environment "Variables={CHAVE=valor}"
```

## Invocar e testar

```bash
aws lambda invoke \
  --function-name <funcao> \
  --payload '{"chave":"valor"}' \
  --cli-binary-format raw-in-base64-out \
  response.json && cat response.json

# Invocação assíncrona (evento)
aws lambda invoke --function-name <funcao> \
  --invocation-type Event \
  --payload '{}' --cli-binary-format raw-in-base64-out out.json
```

## Logs

```bash
aws logs tail /aws/lambda/<funcao> --follow
aws logs tail /aws/lambda/<funcao> --since 1h --filter-pattern ERROR
```

## Versões, aliases e concorrência

```bash
aws lambda publish-version --function-name <funcao>
aws lambda create-alias --function-name <funcao> --name prod --function-version 3
aws lambda update-alias --function-name <funcao> --name prod --function-version 4

aws lambda put-function-concurrency \
  --function-name <funcao> --reserved-concurrent-executions 10
```

## Layers

```bash
aws lambda list-layers
aws lambda publish-layer-version \
  --layer-name <layer> \
  --zip-file fileb://layer.zip \
  --compatible-runtimes python3.13
```

## Dicas

- Memória também define CPU: 1769 MB ≈ 1 vCPU.
- Timeout máximo: 15 minutos. Para mais, use Step Functions ou ECS/Fargate.
- Variáveis de ambiente têm limite total de 4 KB; segredos vão no Secrets Manager.
- Cold start: SnapStart (Java/Python/.NET) ou provisioned concurrency reduzem.
