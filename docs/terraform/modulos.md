---
title: Módulos
description: Blocos reutilizáveis de infraestrutura.
tags: [terraform]
---

# Módulos

Um **recurso coeso por módulo**, sem `provider` hardcoded; cada um com
`main/variables/outputs/versions/README`.

| Módulo | Provisiona |
|--------|-----------|
| `vpc` | VPC, subnets públicas/privadas, rotas |
| `security-groups` | SGs do connector e do RDS |
| `rds-postgresql` | Instância PostgreSQL privada e criptografada |
| `secrets-manager` | Segredos (DB, JWT) |
| `iam` | Roles de privilégio mínimo do App Runner |
| `app-runner` | Serviços App Runner + VPC Connector |
| `cloudwatch` | Log group e (evolução) alarmes |

!!! tip "Por que módulos"
    Reutilização (DRY) e evolução isolada: cada módulo muda no seu ritmo, versionado por tag da
    plataforma. Ver [ADR-0004](../adr/0004-terraform.md).
