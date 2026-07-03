---
title: Backend
description: bookloop-api — Java 21 + Spring Boot.
tags: [backend]
---

# Backend — `bookloop-api`

API REST que concentra as **regras de negócio** e a **autenticação**. Java 21, Spring Boot 3,
arquitetura limpa por domínio.

## Stack

| Camada | Tecnologia |
|--------|-----------|
| Linguagem | Java 21 (LTS) |
| Framework | Spring Boot 3 (Web, Validation) |
| Segurança | Spring Security + JWT (ver [Security & JWT](security-jwt.md)) |
| Persistência | Spring Data JPA / Hibernate |
| Migrações | Flyway (`ddl-auto=validate`) |
| Docs de API | springdoc-openapi (ver [OpenAPI](api-openapi.md)) |

## Envelope de resposta

Toda resposta usa um envelope consistente `ApiResponse<T>`:

```json
{ "success": true, "message": null, "data": { "...": "..." }, "timestamp": "2026-07-03T00:00:00Z" }
```

Erros seguem o mesmo formato, com `success: false` e `message` legível — e, em validação, um
mapa de erros por campo em `data`.

## Tratamento de erros centralizado

Um `@RestControllerAdvice` traduz exceções para o envelope e os status corretos:

| Situação | Status |
|----------|--------|
| Recurso não encontrado | 404 |
| Regra de negócio violada | 409 |
| Validação de payload | 400 (+ mapa de campos) |
| Enum inválido / JSON malformado | 400 |
| Não autenticado | 401 |
| Sem permissão | 403 |
| Inesperado | 500 (logado com stack trace) |

!!! tip "Lição de operação"
    O handler de 500 **loga a causa** (stack trace) no CloudWatch mantendo a mensagem genérica
    ao cliente — mudança que veio de um incidente real (ver [Go Live](../golive/licoes.md)).
