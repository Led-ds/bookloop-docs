---
title: Caso de uso — Solicitar empréstimo
description: Como um leitor pede um livro.
tags: [casos-de-uso]
---

# Solicitar empréstimo

**Quem:** leitor (Bruno). **Por quê:** ler um livro do acervo de outra pessoa.

## Fluxo

```mermaid
sequenceDiagram
    actor Bruno
    participant Web
    participant API
    Bruno->>Web: abre o livro e clica "Solicitar"
    Web->>Bruno: apresenta o termo de responsabilidade
    Bruno->>Web: aceita o termo + define período
    Web->>API: POST /api/v1/rentals (JWT)
    API->>API: valida disponibilidade (RN02) e termo (RN03)
    API-->>Web: 201 Rental (status PENDING)
    API-->>Ana: solicitação aparece em "Meus empréstimos concedidos"
```

## Regras

- Livro precisa estar disponível (RN02); termo é obrigatório (RN03).
- A solicitação nasce `PENDING` e aguarda o dono.

## O que acontece depois

O dono é notificado na sua lista de concessões e decide **aprovar** ou **recusar** — início do
[ciclo do empréstimo](ciclo-emprestimo.md).
