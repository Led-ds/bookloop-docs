---
title: ADR-0007 — App Runner
tags: [adr]
---

# ADR-0007: App Runner como runtime (com ressalva)

- **Status:** Aceito  · **Data:** 2026-07-01

## Contexto
Queremos rodar containers sem operar cluster, a baixo custo.

## Decisão
Usar **AWS App Runner** para backend e frontend na v1.

## Fatos verificados (2026) que qualificam a decisão
1. A AWS **encerrou a entrada de novos clientes** no App Runner em **30/04/2026**; recomenda
   **Amazon ECS Express Mode**. Serviços existentes seguem funcionando.
2. App Runner **só consome imagem de ECR/ECR Public** — não do DockerHub diretamente.

## Consequências e plano
- (+) Simplicidade e baixo custo para contas já clientes.
- (−) Contas novas não conseguem aderir  **migrar para ECS Express Mode** (evolução v1.x).
- Imagens publicadas devem estar no **ECR** (espelhar do DockerHub ou adotar ECR).

!!! warning "Impacto prático"
    Para um ambiente novo, avalie **ECS Express Mode** desde já. A topologia (RDS privado, VPC
    Connector, Secrets, CloudWatch) permanece a mesma.
