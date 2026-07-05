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

## Destruir o ambiente DEV (com segurança)

Camada segura na `bookloop-platform` (scripts + confirmação). **Não** remove o bootstrap
(bucket de state S3 nem tabela de lock DynamoDB).

1. Exporte os secrets exigidos (o Terraform avalia a config toda, mesmo no destroy):
   `export TF_VAR_db_password=...` e `export TF_VAR_jwt_secret=...` (≥ 32 bytes).
2. **Preview** (não destrói nada): `scripts/terraform-plan-destroy-dev.sh` — revise a lista.
3. **Destroy real**: `scripts/terraform-destroy-dev.sh` e confirme digitando exatamente
   `destroy bookloop dev`.
4. Proteções: só roda em `environments/dev`, recusa caminho com `prod`, resolve o `environment` e
   aborta se não for `dev`.
5. **Riscos:** RDS dev é destruído **sem snapshot final** (tire um manual antes se precisar);
   Secrets somem com janela de recuperação de 30 dias; ECR só é removido se os repositórios
   estiverem vazios. Detalhe completo no runbook `destroy-dev.md` da plataforma.

## Ler logs de erro
1. App Runner  serviço  **Logs**  *Application logs*  CloudWatch.
2. Filtre por `ERROR`; procure o stack trace mais recente.

!!! tip "Runbook é para o pior dia"
    Escreva cada procedimento para ser executado sob pressão, "de cima a baixo", sem decisões
    ambíguas.
