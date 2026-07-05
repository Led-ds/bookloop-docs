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
| PUT | `/api/v1/books/{id}` | Edita livro do próprio dono (bloqueado se `RENTED`) | JWT |
| GET | `/api/v1/books/mine` | Livros do usuário logado | JWT |
| POST | `/api/v1/rentals` | Solicita empréstimo | JWT |
| GET | `/api/v1/rentals/mine` | Meus empréstimos | JWT |
| GET | `/api/v1/users/me` | Perfil do usuário logado | JWT |
| PUT | `/api/v1/users/me` | Atualiza perfil (nome, bio, cidade, estado, endereço, bairro, CEP, avatar) | JWT |
| GET | `/api/v1/public/home` | Vitrine pública da Home (stats, livros em destaque) | Público |
| GET | `/actuator/health` | Health check (usado pelo App Runner) | Público |

> A partir da v1.2 os fluxos de aluguel movem o status do livro: **aprovar** → livro `RESERVED`;
> **ativar/retirar** → livro `RENTED`; **devolver** → `AVAILABLE`. Ver
> [Ciclo do empréstimo](../use-cases/ciclo-emprestimo.md).

## Exemplo — login

```bash
curl -X POST https://<host>/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"ana@bookloop.dev","password":"senha12345"}'
```

!!! note "Contrato é fronteira"
    O frontend depende **apenas** deste contrato. Enums (ex.: `Genre`, `RentalStatus`) precisam
    bater exatamente entre back e front — divergências viram bug de 400. Valores atuais:
    `BookStatus = AVAILABLE | RESERVED | RENTED` e
    `RentalStatus = PENDING | APPROVED | ACTIVE | RETURNED | OVERDUE | REJECTED | CANCELLED`. Ver
    [Validação & UX](../frontend/validacao-ux.md).
