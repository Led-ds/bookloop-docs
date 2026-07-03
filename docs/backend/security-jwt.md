---
title: Spring Security & JWT
description: Autenticação stateless por token.
tags: [backend, seguranca]
---

# Spring Security & JWT

Autenticação **stateless**: o cliente envia `Authorization: Bearer <token>` a cada requisição.

## Fluxo de login

```mermaid
sequenceDiagram
    participant Web
    participant API
    participant DB
    Web->>API: POST /auth/login {email, senha}
    API->>DB: carrega usuário
    API->>API: BCrypt.matches(senha, hash)
    alt credenciais válidas
      API->>API: gera access + refresh (HMAC-SHA256)
      API-->>Web: 200 {accessToken, refreshToken, user}
    else inválidas
      API-->>Web: 401 "Email ou senha inválidos."
    end
```

## Regras de segurança

- Rotas públicas: `/auth/**`, catálogo (`GET /books/**`), health e docs.
- Demais rotas exigem autenticação  **401** se ausente; **403** se autenticado sem permissão.
- Chave HMAC construída no _startup_ (mínimo 256 bits); segredo vem do ambiente/Secrets Manager.

## Refresh transparente

O frontend tenta **um** refresh silencioso ao receber 401 antes de deslogar (ver
[Frontend  Arquitetura](../frontend/arquitetura.md)).

!!! warning "Segredo forte, sempre"
    `JWT_SECRET` deve ter ≥ 32 bytes. Curto demais impede a aplicação de subir — proposital:
    falhar cedo é melhor que falhar em produção.
