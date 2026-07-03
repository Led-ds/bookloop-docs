---
title: DDD
description: Domain-Driven Design aplicado ao BookLoop.
tags: [engenharia, ddd]
---

# Domain-Driven Design

O BookLoop usa **DDD tático** para manter as regras onde elas pertencem: no domínio.

```mermaid
mindmap
  root((Domínio BookLoop))
    Book
      Genre
      BookCondition
      BookStatus
    Rental
      RentalStatus
      Termo de responsabilidade
      markLateIfOverdue()
    User
      Role
      Penalidades
```

- [Agregados e entidades](agregados.md) — onde vivem as invariantes.
- [Eventos de domínio](eventos.md) — o que o negócio comunica.

!!! abstract "Regra prática"
    Se uma regra de negócio está num `if` dentro de um controller, ela está **no lugar errado**.
    Ela pertence ao agregado.
