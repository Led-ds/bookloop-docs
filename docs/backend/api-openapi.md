---
title: API (OpenAPI)
description: Contrato REST do BookLoop.
tags: [backend, api]
---

# API — OpenAPI

A API é documentada com **springdoc-openapi**; a UI interativa fica em `/swagger-ui.html` e o
contrato em `/v3/api-docs`.

## Principais recursos

| Método | Rota | Descrição | Auth |
|--------|------|-----------|------|
| POST | `/api/v1/auth/login` | Autentica e retorna tokens | Público |
| POST | `/api/v1/auth/refresh` | Renova o access token | Público |
| GET | `/api/v1/books` | Busca no catálogo (filtros, paginação) | Público |
| GET | `/api/v1/books/{id}` | Detalhe do livro | Público |
| POST | `/api/v1/books` | Cadastra livro | JWT |
| POST | `/api/v1/rentals` | Solicita empréstimo | JWT |
| GET | `/api/v1/rentals/mine` | Meus empréstimos | JWT |

## Exemplo — login

```bash
curl -X POST https://<host>/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"ana@bookloop.dev","password":"senha12345"}'
```

!!! note "Contrato é fronteira"
    O frontend depende **apenas** deste contrato. Enums (ex.: `Genre`, `RentalStatus`) precisam
    bater exatamente entre back e front — divergências viram bug de 400. Ver
    [Validação & UX](../frontend/validacao-ux.md).
