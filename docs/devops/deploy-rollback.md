---
title: Deploy & Rollback
description: Publicar e reverter com segurança.
tags: [devops]
---

# Deploy & Rollback

## Deploy

Os serviços **App Runner puxam a imagem do ECR**. O deploy efetivo é:

1. Build da imagem a partir do `main` atualizado. **Frontend:** `VITE_API_URL` é **build-arg**
   (não runtime) — sem ele, o bundle sai apontando para `localhost`.
2. `docker login` no **ECR** → `docker push` da imagem (`:latest` e/ou `:sha`) para o repositório ECR.
3. `aws apprunner start-deployment --service-arn <arn>` (ou `terraform apply` se a referência de
   imagem mudou). Sem isso, o serviço continua na imagem anterior.
4. Valide `GET /actuator/health` (deve responder 200) e o **hash do bundle** do frontend (tem que
   mudar); acompanhe métricas/logs no CloudWatch.

!!! danger "Mesclar não é deployar"
    O CI hoje publica no **DockerHub**, mas o runtime lê do **ECR** (ver
    [CI/CD](cicd.md)). Por isso um merge só chega ao ar quando a imagem é enviada ao **ECR** e um
    `start-deployment` é disparado. Sintoma típico: "mesclei mas o comportamento antigo persiste"
    → confira o hash do bundle e o `curl /actuator/health`.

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
