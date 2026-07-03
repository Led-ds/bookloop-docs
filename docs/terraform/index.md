---
title: Terraform
description: Infraestrutura como código do BookLoop.
tags: [terraform, iac]
---

# Terraform (IaC)

A infra é descrita em **Terraform** no repositório `bookloop-platform`: módulos reutilizáveis
compostos por ambiente, com **state remoto**.

- [Módulos](modulos.md)
- [State & ambientes](state-ambientes.md)

```
terraform/
  modules/       # vpc, security-groups, rds-postgresql, secrets-manager, iam, app-runner, cloudwatch
  environments/  # dev | homolog | prod (compõem os módulos)
  bootstrap/     # cria o backend de state (S3 + DynamoDB)
  shared/        # versões e convenções
```

!!! abstract "GitOps"
    Mudança de infra entra por **PR**; `terraform plan` é revisado no PR; `apply` após merge.
    Nunca no console.
