---
title: Engineering Handbook
description: Como o BookLoop é construído — arquitetura, DDD e decisões.
tags: [engenharia]
---

# Engineering Handbook

O manual de engenharia descreve **como** o BookLoop é construído e **por que** dessas escolhas.
O princípio central: **o domínio no centro**, frameworks nas bordas.

<div class="bl-grid" markdown>
<div class="bl-card" markdown>
### Arquitetura (C4)
Contexto e contêineres do sistema. [Abrir ](../architecture/index.md)
</div>
<div class="bl-card" markdown>
### Clean & Hexagonal
Camadas, portas e adaptadores. [Abrir ](../architecture/clean-hexagonal.md)
</div>
<div class="bl-card" markdown>
### DDD
Agregados, entidades, eventos. [Abrir ](../ddd/index.md)
</div>
<div class="bl-card" markdown>
### Decisões (ADR)
O registro do "porquê". [Abrir ](../adr/index.md)
</div>
</div>

## Princípios

- **Clean Architecture / Hexagonal** — regra de dependência aponta para dentro.
- **DDD tático** — agregados protegem invariantes; linguagem ubíqua nos nomes.
- **SOLID, DRY, KISS, YAGNI** — simplicidade deliberada.
- **Twelve-Factor** — config por ambiente, logs como stream, sem estado local.
- **Documentation as Code** — este portal faz parte do produto.
