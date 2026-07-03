---
title: DevOps
description: Docker, CI/CD e deploy.
tags: [devops]
---

# DevOps

Automação de ponta a ponta: **build  teste  imagem  publish  deploy**, com Docker e GitHub
Actions.

- [CI/CD](cicd.md)
- [Deploy & Rollback](deploy-rollback.md)

## Imagens

- Multistage; imagem final mínima; usuário não-root.
- Backend: build Maven+JDK21  runtime JRE21. Frontend: build Node  Nginx (fallback SPA).
- Tag = `sha` do commit + `latest` no branch principal.
