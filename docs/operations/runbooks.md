---
title: Runbooks
description: Procedimentos operacionais objetivos.
tags: [operacao, runbook]
---

# Runbooks

## Deploy de uma nova versão
1. Confirme CI verde e imagem publicada (tag = sha).
2. PR no `environments/<env>` com a nova imagem  revise o `plan`.
3. Merge  `apply`  App Runner reimplanta.
4. Valide health e métricas por alguns minutos.

## Rotacionar um segredo
1. Atualize o valor no Secrets Manager (via Terraform, PR).
2. Reimplante o serviço para reinjeção.
3. Valide login e conexões.

## Ler logs de erro
1. App Runner  serviço  **Logs**  *Application logs*  CloudWatch.
2. Filtre por `ERROR`; procure o stack trace mais recente.

!!! tip "Runbook é para o pior dia"
    Escreva cada procedimento para ser executado sob pressão, "de cima a baixo", sem decisões
    ambíguas.
