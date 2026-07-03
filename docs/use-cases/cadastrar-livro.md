---
title: Caso de uso — Cadastrar livro
description: Como um livro entra no acervo.
tags: [casos-de-uso]
---

# Cadastrar livro

**Quem:** dono do acervo (Ana). **Por quê:** tornar um livro disponível para a comunidade.

## Fluxo (Como)

```mermaid
sequenceDiagram
    actor Ana
    participant Web as bookloop-web
    participant API as bookloop-api
    participant DB as PostgreSQL
    Ana->>Web: preenche formulário do livro
    Web->>Web: valida (obrigatórios, limites, URL)
    Web->>API: POST /api/v1/books (JWT)
    API->>API: valida DTO (jakarta.validation)
    API->>DB: persiste Book (status AVAILABLE)
    DB-->>API: ok
    API-->>Web: 201 + Book
    Web-->>Ana: redireciona para o livro
```

## Regras

- Campos obrigatórios: **título** e **autor**. Limites: título ≤ 200, autor ≤ 160, ISBN ≤ 20,
  descrição ≤ 2000. Ver [Validação & UX](../frontend/validacao-ux.md).
- `isPublic` define visibilidade no catálogo (RN05).

## O que acontece depois

O livro entra como `AVAILABLE` e passa a ser **solicitável**. Se `isPublic = true`, aparece no
catálogo público.

!!! warning "Erro comum: 400 no cadastro"
    Mandar **dois ISBNs** em um campo (ex.: `"10, 13"`) estoura o limite de 20 caracteres. A
    validação do front agora avisa antes de enviar; a do backend continua sendo a fonte da verdade.
