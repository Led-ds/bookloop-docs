---
title: Decisões de Arquitetura (ADR)
description: O registro do "porquê" de cada escolha estrutural.
tags: [engenharia, adr]
---

# Architecture Decision Records (ADR)

Um ADR registra **uma decisão**, seu **contexto** e suas **consequências**. Decisões são
imutáveis após aceitas; para mudar, cria-se uma nova ADR que _supersede_ a anterior. Formato:
MADR-lite.

| # | Decisão | Status |
|---|---------|--------|
| [0001](0001-java-21.md) | Java 21 (LTS) | Aceito |
| [0002](0002-spring-boot.md) | Spring Boot 3 | Aceito |
| [0003](0003-react-vite.md) | React + Vite | Aceito |
| [0004](0004-terraform.md) | Terraform (IaC) | Aceito |
| [0005](0005-aws.md) | AWS como nuvem | Aceito |
| [0006](0006-rds-postgresql.md) | RDS PostgreSQL | Aceito |
| [0007](0007-app-runner.md) | App Runner (com ressalva) | Aceito  |

!!! abstract "Por que ADRs importam"
    Sem ADR, o "porquê" evapora e times futuros repetem discussões já resolvidas — ou revertem
    decisões sem entender o motivo original.
