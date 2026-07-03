---
title: Rede e segurança
description: Isolamento do banco e conectividade privada.
tags: [aws, seguranca]
---

# Rede e segurança

O princípio: **o banco nunca é público**; o App Runner o alcança por rede privada.

```mermaid
flowchart LR
    ar[App Runner] --> vc[VPC Connector]
    vc --> sgc[[sg-apprunner-connector]]
    sgc -->|:5432| sgr[[sg-rds]]
    sgr --> rds[(RDS)]
```

- **VPC** dedicada por ambiente; RDS em **subnets privadas**.
- `sg-rds` aceita ingress **apenas** na porta 5432 vindo do `sg-apprunner-connector`.
- Sem `0.0.0.0/0` em ingress de banco; `publicly_accessible = false`.
- Segredos no **Secrets Manager**, injetados como variáveis no App Runner.
- IAM de **privilégio mínimo** (leitura só dos segredos necessários).

!!! note "Defesa em profundidade"
    Rede privada + SG restrito + IAM mínimo + segredos gerenciados. Nenhuma camada sozinha
    protege tudo; juntas, reduzem muito a superfície de ataque. Ver [Segurança](../security/index.md).
