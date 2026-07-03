---
title: ADR-0004 — Terraform
tags: [adr]
---

# ADR-0004: Terraform para IaC

- **Status:** Aceito · **Data:** 2026-01-01

## Contexto
A infra precisa ser reprodutível, revisável e versionada.

## Decisão
**Terraform** com módulos + ambientes + state remoto (S3/DynamoDB).

## Alternativas
- **CloudFormation:** acopla à AWS e é mais verboso.
- **CDK/Pulumi:** poderosos, mas Terraform é o padrão de mercado com menor curva aqui.

## Consequências
- (+) GitOps, reutilização, portabilidade relativa.
- (−) Gerência de state exige disciplina (bootstrap resolve).
