---
title: Operação
description: Rodar o BookLoop no dia a dia.
tags: [operacao]
---

# Operação

Como manter o BookLoop saudável em produção.

- [Runbooks](runbooks.md) — procedimentos passo a passo.
- [Troubleshooting](../troubleshooting/index.md) — diagnóstico de problemas comuns.

## Observabilidade

- **Logs** da aplicação no CloudWatch (App Runner  grupo `.../application`).
- **Métricas**: latência, 5xx, CPU/memória, conexões do RDS.
- **Alarmes** (evolução): 5xx acima do limiar, saturação, falha de health check.
