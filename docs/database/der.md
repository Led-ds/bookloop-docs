---
title: Modelo (DER)
description: Diagrama entidade-relacionamento do BookLoop.
tags: [banco]
---

# Modelo de dados (DER)

```mermaid
erDiagram
    USERS ||--o{ BOOKS : possui
    USERS ||--o{ RENTALS : "toma emprestado"
    BOOKS ||--o{ RENTALS : "é objeto de"

    USERS {
      uuid id PK
      string name
      string email UK
      string password_hash
      string role
      int penalties_count
      boolean active
    }
    BOOKS {
      uuid id PK
      string title
      string author
      string isbn
      string genre
      string book_condition
      string status
      boolean is_public
      uuid owner_id FK
    }
    RENTALS {
      uuid id PK
      uuid book_id FK
      uuid renter_id FK
      uuid owner_id FK
      date start_date
      date end_date
      date return_date
      string status
      boolean term_accepted
    }
```

## Notas de modelagem

- Chaves primárias são **UUID** (`gen_random_uuid()` no PostgreSQL ≥ 13).
- `email` é único (`UK`) — invariante de `User`.
- `isbn` é `VARCHAR(20)` — um único código por livro (ver [Validação & UX](../frontend/validacao-ux.md)).
- `book_condition`/`status`/`genre` guardados como texto do enum (legível em consultas).
