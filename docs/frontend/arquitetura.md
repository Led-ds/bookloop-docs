---
title: Arquitetura do frontend
description: Estado, dados e resiliência de sessão.
tags: [frontend]
---

# Arquitetura do frontend

## Dados de servidor vs. estado de UI

- **TanStack Query** cuida de dados vindos da API (cache, revalidação, loading/erro).
- **Zustand** guarda estado de sessão (tokens, usuário).
- Componentes ficam finos: pedem dados via hooks e renderizam.

## Cliente HTTP resiliente

```mermaid
sequenceDiagram
    participant UI
    participant Axios
    participant API
    UI->>Axios: request (anexa Bearer)
    Axios->>API: chamada
    API-->>Axios: 401
    Axios->>API: POST /auth/refresh (1x)
    alt refresh ok
      Axios->>API: repete request original
      API-->>UI: 200
    else falhou
      Axios->>UI: logout
    end
```

O interceptor injeta o token em toda requisição e tenta **um** refresh transparente no 401 antes
de deslogar — sessão mais suave para o usuário.

!!! tip "Contratos tipados"
    `src/types` espelha o backend (envelope `ApiResponse`, enums). Manter isso em dia evita a
    classe de bugs "funciona no back, quebra no front".
