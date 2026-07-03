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
    Note over GH: deploy AWS = evolução (v1.x)
```

| Workflow | Para | Passos |
|----------|------|--------|
| `backend-java.yml` | Spring Boot | checkout, Java 21, cache Maven, build, test, docker, push |
| `frontend-react.yml` | React/Vite | checkout, Node, cache npm, install, build, docker, push |

!!! info "Docs também têm CI"
    Este portal builda em CI (`mkdocs build --strict`) e publica no GitHub Pages a cada push na
    `main`. Documentação quebrada **falha o build**.
