---
title: Topologia AWS
description: Como os componentes se conectam na nuvem.
tags: [aws]
---

# Topologia de implantação

```mermaid
flowchart TB
    user([Usuário]) -->|HTTPS| fe[App Runner: Frontend]
    fe -->|HTTPS| be[App Runner: Backend]
    be -->|VPC Connector :5432| db[(RDS PostgreSQL - privado)]
    be --> sm[Secrets Manager]
    be --> cw[CloudWatch]
    ecr[(ECR)] -->|pull image| fe
    ecr -->|pull image| be
```

## Ambientes

`dev`, `homolog`, `prod` — mesma topologia, dimensionamentos diferentes (RDS maior e Multi-AZ em
prod, mínimos em dev). Promoção via PR (GitOps).

!!! tip "Por que essa forma"
    App Runner remove a operação de cluster; RDS entrega um Postgres gerenciado. O resultado é
    uma nuvem que **uma pessoa consegue operar**. Ver [ADR-0005](../adr/0005-aws.md) e
    [ADR-0006](../adr/0006-rds-postgresql.md).
