---
title: Persistência (JPA/Flyway)
description: Como o estado é guardado e evoluído.
tags: [backend, banco]
---

# Persistência — JPA & Flyway

## Estratégia

- **Hibernate/JPA** para mapear agregados a tabelas.
- **Flyway** como fonte da verdade do schema. `spring.jpa.hibernate.ddl-auto=validate` garante
  que o código **valide** contra o schema migrado — nunca o altere sozinho.

```mermaid
flowchart LR
    start[App sobe] --> fw[Flyway aplica V1, V2, ...]
    fw --> val[Hibernate valida o schema]
    val --> ready[Pronto para servir]
```

## Migrações

- `V1__init.sql` — schema (users, books, rentals).
- `V2__seed.sql` — dados de exemplo (usuários e livros de teste).

Ver [Banco  Migrações](../database/migracoes.md) e o [DER](../database/der.md).

!!! danger "Armadilha de produção"
    Se o app subir com `ddl-auto=none` **e** Flyway desabilitado por variável de ambiente, o
    banco pode ficar sem as tabelas — e a primeira consulta estoura (surge como 500 no login).
    Sempre confirme que as migrações rodaram no RDS-alvo. Ver [Troubleshooting](../troubleshooting/index.md).
