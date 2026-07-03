---
title: ADR-0002 — Spring Boot
tags: [adr]
---

# ADR-0002: Spring Boot 3 como framework

- **Status:** Aceito · **Data:** 2026-01-01

## Contexto
Precisamos de produtividade, segurança e integração com o ecossistema Java.

## Decisão
Usar **Spring Boot 3** (Web, Security, Data JPA, Validation) sobre Jakarta EE 10.

## Alternativas
- **Quarkus/Micronaut:** startup menor, porém ecossistema/experiência do time menores aqui.

## Consequências
- (+) Ecossistema vasto, segurança madura, comunidade.
- (−) Imagem/heap maiores que nativos — aceitável para o estágio atual.
