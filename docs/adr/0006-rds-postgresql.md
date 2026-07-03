---
title: ADR-0006 — RDS PostgreSQL
tags: [adr]
---

# ADR-0006: RDS PostgreSQL como banco

- **Status:** Aceito · **Data:** 2026-01-01

## Contexto
O domínio é relacional (usuários, livros, empréstimos com integridade referencial).

## Decisão
**PostgreSQL gerenciado (RDS)**, privado e criptografado; `gen_random_uuid()` nativo (PG ≥ 13).

## Alternativas
- **NoSQL:** não se justifica — os dados são relacionais.
- **Postgres auto-gerenciado:** mais operação sem ganho.

## Consequências
- (+) Integridade, SQL rico, backups gerenciados.
- (−) Custo de instância — mínimo em dev, Multi-AZ só em prod.
