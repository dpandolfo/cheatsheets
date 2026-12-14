# AWS S3 & CloudFront — Cheatsheet

Comandos essenciais para buckets S3 e distribuições CloudFront.

## S3: buckets e objetos

```bash
aws s3 ls                                  # lista buckets
aws s3 ls s3://<bucket>/ --recursive --human-readable --summarize
aws s3 mb s3://<bucket> --region sa-east-1
aws s3 rb s3://<bucket> --force            # remove bucket e conteúdo

aws s3 cp arquivo.txt s3://<bucket>/pasta/
aws s3 cp s3://<bucket>/pasta/arquivo.txt .
aws s3 mv arquivo.txt s3://<bucket>/
aws s3 rm s3://<bucket>/arquivo.txt
aws s3 sync ./site s3://<bucket> --delete  # espelha diretório local
```

## S3: sincronização e site estático

```bash
# Publicar site estático com cache diferenciado
aws s3 sync ./dist s3://<bucket> --delete \
  --cache-control "public,max-age=31536000,immutable" \
  --exclude "*.html"
aws s3 sync ./dist s3://<bucket> \
  --cache-control "no-cache" --include "*.html"

aws s3 website s3://<bucket> \
  --index-document index.html --error-document index.html
```

## S3: segurança e versionamento

```bash
aws s3api put-bucket-versioning --bucket <bucket> \
  --versioning-configuration Status=Enabled
aws s3api list-object-versions --bucket <bucket> --prefix arquivo.txt

aws s3api put-public-access-block --bucket <bucket> \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# URL temporária assinada (1 hora)
aws s3 presign s3://<bucket>/arquivo.txt --expires-in 3600
```

## CloudFront

```bash
aws cloudfront list-distributions --output table
aws cloudfront get-distribution --id <dist-id>

# Invalidar cache após deploy
aws cloudfront create-invalidation \
  --distribution-id <dist-id> \
  --paths "/*"

aws cloudfront list-invalidations --distribution-id <dist-id>
```

## Dicas

- Prefira Origin Access Control (OAC): bucket privado, só o CloudFront lê.
- Invalidação de `/*` conta como um caminho; os primeiros 1.000/mês são grátis.
- Para SPA, configure erro 403/404 → `/index.html` com status 200.
- `sync --delete` apaga no destino o que não existe na origem: confira o bucket.
