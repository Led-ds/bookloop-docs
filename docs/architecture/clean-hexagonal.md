---
title: Clean & Hexagonal
description: Camadas, portas e adaptadores no backend.
tags: [arquitetura]
---

# Clean Architecture & Hexagonal

O backend segue a **regra de dependência**: o código aponta para dentro. O domínio não sabe que
existe Spring, JPA ou HTTP.

```mermaid
flowchart TB
    subgraph Bordas
      http[Controllers REST]
      persist[Repositories JPA]
      sec[Security / JWT]
    end
    subgraph Aplicação
      services[Application Services / Casos de uso]
      dto[DTOs / Mappers]
    end
    subgraph Domínio
      agg[Agregados / Entidades / VOs]
      rules[Regras de negócio]
    end
    http --> services --> agg
    persist --> services
    sec --> http
    services --> dto
```

## Camadas (por domínio)

```
<dominio>/
  domain/          # entidades, VOs, invariantes, portas (interfaces de repositório)
  application/     # casos de uso, DTOs, mappers
  api/             # controllers REST (adaptadores de entrada)
  infrastructure/  # implementações (adaptadores de saída)
```

## Por que assim

- **Testabilidade:** o domínio roda sem subir o Spring.
- **Troca de tecnologia sem dor:** trocar detalhe de infra não toca a regra de negócio.
- **Clareza:** cada pacote tem uma razão de existir.

!!! note "Ubiquidade da linguagem"
    Os nomes no código são os nomes do negócio: `Book`, `Rental`, `markLateIfOverdue()`. Ver
    [DDD](../ddd/index.md).
