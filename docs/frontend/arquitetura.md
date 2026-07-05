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
de deslogar — sessão mais suave para o usuário. O fluxo de refresh/redirect só dispara quando há
**sessão** (refresh token presente) e a chamada **não é pública** (`/public/**`): assim um 401 na
Home não logada apenas cai no fallback, sem expulsar o usuário para o login. O logout do botão
navega para a Home (`/`); o redirect para `/login` fica reservado à expiração real de sessão.

## Estrutura e rotas

- **`/`** — landing **pública** (sem guard); **`/login`**, **`/register`**.
- **`/app/*`** — área logada atrás de `ProtectedRoute` (redireciona não autenticado): catálogo,
  detalhe de livro, **edição** (`/app/books/:id/edit`), **perfil** (`/app/profile`), meus aluguéis,
  empréstimos, cadastro de livro.
- Camadas separadas: `api/` (axios), `features/` (hooks + páginas), `components/ui/` (design system),
  `store/` (Zustand).

## Design system (v1.2)

Paleta **verde-floresta + creme/bege** e tipografia serifada **Fraunces** nos títulos, expostas como
**tokens** no Tailwind (`background`, `primary`, `secondary`, `accent`, `muted`, `border`…). Átomos
próprios (`Button`, `Avatar` com fallback de inicial, `StatusBadge`, `StarRating`, `Field`, `Input`,
`toast`). A escala `brand` legada é mantida para compatibilidade.

## Home pública (dados reais com fallback)

A landing consome `GET /api/v1/public/home` via um `apiCommunityRepository` que **cai para um mock
por método** em caso de falha — a Home nunca quebra se o backend público estiver fora. Capas e
estatísticas ficam reais quando o backend v1.2 está no ar.

## Perfil, edição e notificações

- **Perfil** (`/app/profile`): card com avatar (imagem do perfil ou inicial), edição inline do
  contrato v1.2 (`name/bio/city/state/addressLine/neighborhood/postalCode/avatarUrl`) via
  `PUT /users/me`, e abas com estados vazios.
- **Edição de livro**: `BookForm` compartilhado entre cadastro e edição (sem duplicar validação);
  botão "Editar" só para o dono.
- **Notificações**: sino in-app no header, alimentado pelo módulo de notificações do backend.

!!! tip "Contratos tipados"
    `src/types` espelha o backend (envelope `ApiResponse`, enums). Manter isso em dia evita a
    classe de bugs "funciona no back, quebra no front".
