---
title: CI/CD
description: Pipelines reutilizáveis.
tags: [devops, ci]
---

# CI/CD

Os pipelines vivem como **reusable workflows** na `bookloop-platform`; os apps os chamam com
poucas linhas.

```mermaid
sequenceDiagram
    participant Dev
    participant GH as GitHub Actions
    participant DH as Registry
    Dev->>GH: push / PR
    GH->>GH: build + test
    GH->>GH: docker build
    GH->>DH: login + push (secrets)
    Note over GH,DH: hoje o push vai para o DockerHub
    Note over GH: App Runner puxa do ECR (ver aviso abaixo)
```

| Workflow | Para | Passos |
|----------|------|--------|
| `backend-java.yml` | Spring Boot | checkout, Java 21, cache Maven, build, test, docker, push |
| `frontend-react.yml` | React/Vite | checkout, Node, cache npm, install, build, docker, push |

!!! danger "Atenção: registro do CI ≠ registro do runtime"
    Hoje os workflows publicam a imagem no **DockerHub**, mas os serviços **App Runner puxam do
    ECR**. Consequência real: mesclar/rebuildar **não atualiza** o ambiente sozinho — a imagem
    precisa chegar ao **ECR** (push manual no ECR + `aws apprunner start-deployment`), senão o
    serviço segue rodando a imagem antiga. Correção planejada: migrar o CI para **push no ECR via
    OIDC** e habilitar `auto_deployments_enabled`. Enquanto isso, ver
    [Deploy & Rollback](deploy-rollback.md).

!!! info "Docs também têm CI"
    Este portal builda em CI (`mkdocs build --strict`) e publica no GitHub Pages a cada push na
    `main`. Documentação quebrada **falha o build**.
