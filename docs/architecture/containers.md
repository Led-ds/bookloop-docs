---
title: Visão de contêineres
description: C4 nível 2 — web, api e banco.
tags: [arquitetura]
---

# C4 — Contêineres

```mermaid
C4Container
    title Contêineres — BookLoop
    Person(user, "Usuário")
    Container(web, "bookloop-web", "React + Vite", "SPA servida por Nginx")
    Container(api, "bookloop-api", "Java 21 + Spring Boot", "API REST, regras de negócio, JWT")
    ContainerDb(db, "PostgreSQL", "RDS", "Livros, usuários, empréstimos")
    Container(secrets, "Secrets Manager", "AWS", "Credenciais e chaves")
    Rel(user, web, "Acessa", "HTTPS")
    Rel(web, api, "Chama", "JSON/HTTPS")
    Rel(api, db, "Lê/grava", "JDBC")
    Rel(api, secrets, "Lê segredos", "SDK")
```

## Responsabilidades

| Contêiner | Responsabilidade | Não faz |
|-----------|------------------|---------|
| `bookloop-web` | Experiência do usuário, validação de entrada, chamadas à API | Regras de negócio |
| `bookloop-api` | Regras de negócio, autenticação, persistência | Renderização de UI |
| PostgreSQL | Estado relacional durável | Lógica de negócio |

!!! tip "Fronteira clara = evolução barata"
    Como o front não conhece o banco e a API não conhece a UI, cada um evolui no seu ritmo. O
    contrato entre eles é a **API REST** (ver [OpenAPI](../backend/api-openapi.md)).
