# AWS Data Engineering — Cheatsheet

Comandos essenciais das principais ferramentas de dados da AWS:
S3, Glue, Athena, EMR, Redshift, Kinesis, Lake Formation e Step Functions.

## S3: comandos que mais salvam

```bash
# Tamanho e contagem por prefixo
aws s3 ls s3://<bucket>/dados/ --recursive --summarize --human-readable

# Sync com filtros (só Parquet, excluindo temporários)
aws s3 sync ./dados s3://<bucket>/dados \
  --exclude "*" --include "*.parquet" --exclude "*_SUCCESS*"

# Sync só do que mudou, sem apagar destino
aws s3 sync s3://<origem>/dados s3://<destino>/dados --size-only

# Copiar entre buckets mudando storage class
aws s3 cp s3://<bucket>/arquivo.parquet s3://<bucket>/arquivo.parquet \
  --storage-class GLACIER_IR

# Metadados e checksum de um objeto
aws s3api head-object --bucket <bucket> --key dados/arquivo.parquet

# Listar com paginação e filtro JMESPath (só chaves .parquet)
aws s3api list-objects-v2 --bucket <bucket> --prefix dados/ \
  --query "Contents[?ends_with(Key, '.parquet')].Key" --output text

# URL assinada para download temporário
aws s3 presign s3://<bucket>/dados/arquivo.parquet --expires-in 3600

# Restaurar objeto do Glacier (expedited, 1 dia)
aws s3api restore-object --bucket <bucket> --key arquivo.parquet \
  --restore-request Days=1,GlacierJobParameters={Tier=Expedited}

# Inventário e analytics do bucket
aws s3api list-bucket-inventory-configurations --bucket <bucket>
aws s3api get-bucket-lifecycle-configuration --bucket <bucket>
```

Boas práticas de layout no S3 (data lake):

- Particione por data: `s3://bucket/tabela/ano=2026/mes=12/dia=13/`
- Formato colunar (Parquet/Iceberg) em vez de CSV/JSON para analytics.
- Arquivos entre 128 MB e 1 GB: evite milhões de arquivos pequenos.
- Lifecycle: Standard → Intelligent-Tiering/Glacier para dados frios.
- Criptografia padrão SSE-S3 ou SSE-KMS; Block Public Access sempre ligado.

## Glue (ETL e catálogo)

```bash
aws glue list-jobs --output table
aws glue start-job-run --job-name <job> \
  --arguments '{"--data_inicio":"2026-12-01"}'
aws glue get-job-runs --job-name <job> --max-results 5
aws glue get-job-run --job-name <job> --run-id <run-id>

# Crawlers e catálogo
aws glue list-crawlers
aws glue start-crawler --name <crawler>
aws glue get-databases
aws glue get-tables --database-name <db>
aws glue get-table --database-name <db> --name <tabela>
aws glue get-partitions --database-name <db> --table-name <tabela> --max-results 10
```

## Athena (SQL no S3)

```bash
aws athena start-query-execution \
  --query-string "SELECT count(*) FROM <db>.<tabela> WHERE ano='2026'" \
  --query-execution-context Database=<db> \
  --result-configuration OutputLocation=s3://<bucket>/athena-results/

aws athena get-query-execution --query-execution-id <id>
aws athena get-query-results --query-execution-id <id> --output table
aws athena list-work-groups
```

Dica: filtre sempre pelas colunas de partição e selecione só as colunas
necessárias — Athena cobra por bytes escaneados.

## EMR (Spark/Hadoop)

```bash
aws emr list-clusters --active --output table
aws emr describe-cluster --cluster-id <id>
aws emr add-steps --cluster-id <id> --steps Type=Spark,Name="job",ActionOnFailure=CONTINUE,Args=[--deploy-mode,cluster,s3://<bucket>/job.py]
aws emr list-steps --cluster-id <id>
aws emr terminate-clusters --cluster-ids <id>
```

Para jobs curtos, prefira EMR Serverless ou Glue: sem cluster para gerenciar.

## Redshift

```bash
aws redshift describe-clusters --output table
aws redshift-data execute-statement \
  --cluster-identifier <cluster> --database <db> \
  --sql "SELECT count(*) FROM <tabela>"
aws redshift-data describe-statement --id <id>
aws redshift-data get-statement-result --id <id>
```

Carga em massa a partir do S3 (dentro do SQL):

```sql
COPY tabela FROM 's3://bucket/dados/'
IAM_ROLE 'arn:aws:iam::<conta>:role/<role>'
FORMAT AS PARQUET;
```

## Kinesis (streaming)

```bash
aws kinesis list-streams
aws kinesis describe-stream-summary --stream-name <stream>
aws kinesis put-record --stream-name <stream> \
  --partition-key <chave> --data "$(echo -n '{"evento":"clique"}' | base64)"
aws kinesis get-shard-iterator --stream-name <stream> \
  --shard-id shardId-000000000000 --shard-iterator-type LATEST
```

Firehose entrega direto no S3/Redshift sem código de consumidor:
`aws firehose list-delivery-streams`.

## Lake Formation (governança)

```bash
aws lakeformation list-resources
aws lakeformation get-data-lake-settings
aws lakeformation list-permissions --resource-type TABLE
aws lakeformation grant-permissions \
  --principal DataLakePrincipalIdentifier=arn:aws:iam::<conta>:role/<role> \
  --resource '{"Table":{"DatabaseName":"<db>","Name":"<tabela>"}}' \
  --permissions SELECT
```

## Step Functions (orquestração)

```bash
aws stepfunctions list-state-machines --output table
aws stepfunctions start-execution \
  --state-machine-arn <arn> --input '{"data":"2026-12-13"}'
aws stepfunctions describe-execution --execution-arn <arn>
aws stepfunctions get-execution-history --execution-arn <arn>
```

## Dicas de arquitetura

- Bronze/silver/gold: camadas separadas por prefixo ou bucket, com permissões distintas.
- Iceberg/Delta sobre S3 para ACID, time travel e evolução de schema.
- Partição por data de evento, não de ingestão, quando a consulta é por evento.
- Monitore custo por serviço com Cost Explorer e tags por pipeline.
