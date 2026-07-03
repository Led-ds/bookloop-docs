---
title: Troubleshooting
description: Diagnóstico de problemas comuns e reais.
tags: [operacao, troubleshooting]
---

# Troubleshooting

Casos reais enfrentados no BookLoop e como diagnosticá-los.

## Login retorna 500 "Ocorreu um erro inesperado."

**O que significa:** caiu no handler genérico — **não** é senha inválida (isso seria 401). Algo
lançou uma exceção não mapeada, tipicamente na **consulta ao banco** durante a autenticação
(surge como `InternalAuthenticationServiceException`).

```mermaid
flowchart TD
    e[500 no login] --> log{Stack trace no CloudWatch?}
    log -- não --> fix[Garanta que o handler loga a exceção]
    log -- sim --> cause{Qual erro?}
    cause -- relation users does not exist --> db[Banco não migrado/seed ausente ou DB_URL errado]
    cause -- Connection refused/timeout --> net[Conectividade RDS / SG]
```

**Passos:** confirme que o handler de 500 **loga** o stack trace; reproduza; leia o CloudWatch;
rode `SELECT email FROM users;` no RDS-alvo.

## Cadastro de livro retorna 400 (Bad Request)

**Causa comum:** validação. Ex.: **ISBN com mais de 20 caracteres** (dois códigos em um campo).
O corpo da resposta traz o campo em `data`. **Correção:** um único ISBN; o front agora avisa
antes de enviar. Ver [Validação & UX](../frontend/validacao-ux.md).

!!! note "Toda falha vira aprendizado"
    Esses dois casos geraram melhorias permanentes — logging no backend e validação no front.
    Registro completo em [Go Live  Lições](../golive/licoes.md).
