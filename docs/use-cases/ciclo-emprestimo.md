---
title: Caso de uso — Ciclo do empréstimo
description: De PENDING a RETURNED, com o caminho do atraso.
tags: [casos-de-uso]
---

# Ciclo do empréstimo

**Quem:** dono e leitor. **Por quê:** garantir que o livro vá e volte com responsabilidade.

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> APPROVED: dono aprova
    PENDING --> REJECTED: dono recusa
    PENDING --> CANCELLED: leitor cancela
    APPROVED --> ACTIVE: retirada
    ACTIVE --> RETURNED: devolução no prazo
    ACTIVE --> LATE: venceu o prazo
    LATE --> RETURNED: devolução tardia
```

## Detalhe importante: como o atraso vira `LATE`

O atraso é detectado na **leitura** das listas do usuário e **persistido** — a transição é
responsabilidade do domínio (`Rental.markLateIfOverdue()`).

!!! tip "Decisão de implementação"
    Na v1, a marcação de `LATE` acontece ao listar empréstimos (em transação gravável, para que
    a mudança persista). O caminho limpo a médio prazo é um **job agendado** — registrado no
    [Roadmap](../roadmap/index.md).

## O que acontece depois

Devolvido, o livro volta a `AVAILABLE` e o histórico de ambos é atualizado. Atrasos recorrentes
alimentam a contagem de **penalidades** (sinal de confiança da rede).
