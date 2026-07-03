---
title: Cloud (AWS)
description: Onde e como o BookLoop roda na AWS.
tags: [cloud, aws]
---

# Cloud — AWS

A infraestrutura é **provisionada por Terraform** (repositório `bookloop-platform`) e roda em
AWS com foco em **baixo custo e baixa operação**.

<div class="bl-grid" markdown>
<div class="bl-card" markdown>
### Topologia
App Runner + RDS + Secrets + CloudWatch. [Abrir ](topologia.md)
</div>
<div class="bl-card" markdown>
### Rede & segurança
VPC, subnets privadas, Security Groups. [Abrir ](rede-seguranca.md)
</div>
</div>

## Serviços usados

| Serviço | Papel |
|---------|-------|
| App Runner | Executa os containers (backend e frontend) |
| RDS PostgreSQL | Banco gerenciado em subnets privadas |
| ECR | Registry de imagens consumido pelo App Runner |
| Secrets Manager | Credenciais e chaves |
| CloudWatch | Logs, métricas, alarmes |
| IAM / VPC / SG | Identidade, rede e isolamento |

!!! warning "Realidade do App Runner (verificada em 2026)"
    A AWS **encerrou a entrada de novos clientes** no App Runner em 30/04/2026 e recomenda o
    **Amazon ECS Express Mode**. Além disso, o App Runner **só puxa imagem de ECR/ECR Public**,
    não do DockerHub. Detalhes e plano em [ADR-0007](../adr/0007-app-runner.md).
