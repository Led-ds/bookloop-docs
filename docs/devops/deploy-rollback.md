---
title: Deploy & Rollback
description: Publicar e reverter com segurança.
tags: [devops]
---

# Deploy & Rollback

## Deploy

1. CI publica a imagem (tag = sha).
2. PR no `environments/<env>` aponta para a nova imagem.
3. `terraform apply` (após merge)  App Runner reimplanta.
4. Valide `/actuator/health` e métricas no CloudWatch.

## Rollback

```mermaid
flowchart LR
    prob[Regressão/5xx] --> id[Identifica sha estável]
    id --> pr[PR aponta imagem estável]
    pr --> apply[apply] --> ok[App Runner reimplanta versão anterior]
```

!!! warning "Migrações e rollback"
    Rollback de **aplicação** é simples; de **schema**, não. Prefira migrações aditivas para que
    a versão anterior continue compatível.
