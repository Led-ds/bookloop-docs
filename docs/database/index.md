---
title: Banco de dados
description: Modelo relacional do BookLoop.
tags: [banco]
---

# Banco de dados

**PostgreSQL** (RDS em produção). O schema é versionado por Flyway e validado pelo Hibernate no
startup.

- [Modelo (DER)](der.md) — tabelas e relacionamentos.
- [Migrações](migracoes.md) — como o schema evolui.

!!! note "Privado por padrão"
    Em produção o banco fica em subnets privadas, sem acesso público. Ver [Cloud  Rede e
    segurança](../aws/rede-seguranca.md).
