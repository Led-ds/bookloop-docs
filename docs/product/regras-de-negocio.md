---
title: Regras de negócio
description: As invariantes que o sistema garante.
tags: [produto, regras]
---

# Regras de negócio

As regras abaixo são **invariantes**: o sistema deve preservá-las sempre.

| # | Regra | Por quê |
|---|-------|---------|
| RN01 | Todo empréstimo tem **um dono**, **um leitor** e **um prazo**. | Responsabilidade é o núcleo do produto. |
| RN02 | Um livro `RENTED` não pode ser emprestado novamente. | Evita duplo compromisso. |
| RN03 | O empréstimo exige **aceite do termo** de responsabilidade. | Formaliza o combinado. |
| RN04 | Passado o prazo sem devolução, o empréstimo fica **`LATE`**. | Torna o atraso visível e rastreável. |
| RN05 | Livro **privado** não aparece no catálogo público. | Respeito à privacidade do dono. |
| RN06 | Ações sobre um livro/empréstimo são restritas às partes envolvidas (ou `ADMIN`). | Segurança e confiança. |

## Ciclo de estados do empréstimo

```mermaid
stateDiagram-v2
    [*] --> PENDING: leitor solicita
    PENDING --> APPROVED: dono aprova
    PENDING --> REJECTED: dono recusa
    APPROVED --> ACTIVE: retirada confirmada
    ACTIVE --> RETURNED: devolução no prazo
    ACTIVE --> LATE: prazo expirou
    LATE --> RETURNED: devolução tardia
    PENDING --> CANCELLED: leitor cancela
    REJECTED --> [*]
    RETURNED --> [*]
    CANCELLED --> [*]
```

!!! info "De regra a código"
    Essas invariantes vivem no **domínio** (ver [DDD](../ddd/index.md)) — não espalhadas em
    controllers. A transição para `LATE`, por exemplo, é responsabilidade da entidade `Rental`.
