---
title: Eventos de domínio
description: O que o negócio comunica quando algo acontece.
tags: [ddd]
---

# Eventos de domínio

Eventos capturam **fatos do negócio** ("algo aconteceu"). Na v1 eles são conceituais/in-process;
a materialização (publicação/assinatura) é evolução planejada.

```mermaid
flowchart LR
    A[BookRegistered] --> C[Atualiza catálogo]
    B[RentalRequested] --> D[Notifica dono]
    E[RentalApproved] --> F[Bloqueia livro]
    G[RentalReturned] --> H[Libera livro + histórico]
    I[RentalOverdue] --> J[Marca LATE + penalidade]
```

| Evento | Disparado quando | O que acontece depois |
|--------|------------------|-----------------------|
| `BookRegistered` | Um livro é cadastrado | Entra no catálogo (se público) |
| `RentalRequested` | Leitor solicita | Dono vê a solicitação |
| `RentalApproved` | Dono aprova | Livro fica indisponível |
| `RentalReturned` | Devolução | Livro volta a `AVAILABLE` |
| `RentalOverdue` | Prazo expira | `LATE` + penalidade |

!!! note "Em evolução :material-progress-clock:"
    Publicação real de eventos (ex.: mensageria para notificações por e-mail) está no
    [Roadmap](../roadmap/index.md) para **v2.0**. Na v1, o efeito é aplicado de forma síncrona.
