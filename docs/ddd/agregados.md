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
    **Invariantes:** um livro `RENTED` não fica disponível; visibilidade controlada por `isPublic`.

=== "Rental"
    **Raiz:** `Rental`. **Enum:** `RentalStatus`.
    **Invariantes:** transições de estado válidas (ver [ciclo](../use-cases/ciclo-emprestimo.md));
    `markLateIfOverdue()` marca atraso; termo aceito é obrigatório para iniciar.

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
      +markLateIfOverdue()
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
    para `LATE`?" é o próprio `Rental`.
