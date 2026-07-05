---
title: Agregados e entidades
description: Os limites de consistência do BookLoop.
tags: [ddd]
---

# Agregados e entidades

Um **agregado** é um limite de consistência: tudo dentro dele muda junto e respeita as mesmas
invariantes.

## Agregados

=== "Book"
    **Raiz:** `Book`. **VOs/enums:** `Genre`, `BookCondition`, `BookStatus`.
    **Status:** `AVAILABLE` · `RESERVED` · `RENTED`. **Invariantes:** aprovar um pedido reserva o
    livro (`RESERVED`); ativar/retirar o marca `RENTED`; devolver volta a `AVAILABLE`. Visibilidade
    pública controlada por `isPublic`; um livro `RENTED` não pode ser editado.

=== "Rental"
    **Raiz:** `Rental`. **Enum:** `RentalStatus`.
    **Status:** `PENDING` · `APPROVED` · `ACTIVE` · `RETURNED` · `OVERDUE` · `REJECTED` · `CANCELLED`.
    **Invariantes:** transições de estado válidas (ver [ciclo](../use-cases/ciclo-emprestimo.md));
    atraso é representado por `OVERDUE`; termo aceito é obrigatório para iniciar.

=== "User"
    **Raiz:** `User`. **Enum:** `Role` (`USER`, `ADMIN`).
    **Invariantes:** e-mail único; contagem de penalidades reflete atrasos.

## Diagrama de relacionamento (conceitual)

```mermaid
classDiagram
    class Book {
      +UUID id
      +String title
      +String author
      +Genre genre
      +BookCondition condition
      +BookStatus status
      +boolean isPublic
      +isPublic() boolean
    }
    class Rental {
      +UUID id
      +RentalStatus status
      +LocalDate endDate
      +markOverdueIfLate()
    }
    class User {
      +UUID id
      +String email
      +Role role
      +int penaltiesCount
    }
    User "1" --> "N" Book : possui
    User "1" --> "N" Rental : toma emprestado
    Book "1" --> "N" Rental : é objeto de
```

!!! warning "Não vaze o agregado"
    Repositórios retornam raízes de agregado; a aplicação orquestra, mas quem decide "posso mudar
    para `OVERDUE`?" é o próprio `Rental`.
