---
title: Frontend
description: bookloop-web — React + Vite.
tags: [frontend]
---

# Frontend — `bookloop-web`

SPA em **React + TypeScript**, empacotada por **Vite** e servida por Nginx em produção.

## Stack

| Área | Tecnologia |
|------|-----------|
| UI | React 19 + TypeScript |
| Build | Vite |
| Dados de servidor | TanStack Query |
| Estado global | Zustand |
| HTTP | Axios (com interceptors) |
| Estilo | Tailwind CSS |

## Estrutura

```
src/
  api/         # chamadas HTTP por recurso (auth, books, rentals)
  components/  # UI reutilizável (ui/*) e layout
  features/    # telas por domínio (auth, books, rentals)
  lib/         # api client, tratamento de erro, validação, utils
  store/       # Zustand (auth)
  types/       # contratos espelhando o backend
```

Ver [Arquitetura do front](arquitetura.md) e [Validação & UX](validacao-ux.md).
