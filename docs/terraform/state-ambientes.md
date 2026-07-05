---
title: State & ambientes
description: Estado remoto e composição por ambiente.
tags: [terraform]
---

# State remoto & ambientes

## State remoto

O state fica em **S3** (versionado, criptografado) com **lock em DynamoDB**, provisionado pelo
`bootstrap/` (uma vez por conta).

```mermaid
flowchart LR
    boot[bootstrap] --> s3[(S3: tfstate)]
    boot --> ddb[(DynamoDB: lock)]
    dev[environments/dev] --> s3
    homolog[environments/homolog] --> s3
    prod[environments/prod] --> s3
```

## Ambientes

Cada ambiente tem sua **key** de state e compõe os módulos. Fluxo de promoção:

```
dev    homolog    prod   (sempre via PR)
```

!!! warning "Destruir um ambiente não apaga o state"
    O `destroy` de um ambiente (ex.: dev, via `scripts/terraform-destroy-dev.sh`) remove os recursos
    daquele ambiente, mas **não** toca no `bootstrap` (bucket de state S3 + lock DynamoDB) — que é um
    root separado. Ver runbook [Destruir o ambiente DEV](../operations/runbooks.md).

!!! note "Ovo e galinha, resolvido"
    O `bootstrap` usa state **local** (só ele), porque cria o próprio backend remoto que os
    ambientes usarão. Ver [ADR-0003 (na plataforma)] — resumo em [Terraform](index.md).
