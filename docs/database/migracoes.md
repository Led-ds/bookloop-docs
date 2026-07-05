---
title: Migrações
description: Evolução do schema com Flyway.
tags: [banco]
---

# Migrações (Flyway)

O schema evolui **apenas** por migrações versionadas. Nunca alteramos o banco pelo console.

| Versão | Arquivo | Conteúdo |
|--------|---------|----------|
| V1 | `V1__init.sql` | Cria `users`, `books`, `rentals` e índices |
| V2 | `V2__seed.sql` | Semeia usuários e livros de teste |
| V3 | `V3__notifications.sql` | Tabela de notificações (módulo in-app) — *em branch, ainda não mesclada* |
| V4 | `V4__status_standardization.sql` | Padroniza status: `UNAVAILABLE`→`AVAILABLE`+`is_public=false`; `LATE`→`OVERDUE` |
| V5 | `V5__user_profile.sql` | Adiciona colunas de perfil ao `users` (cidade, estado, endereço, bairro, CEP, `profile_completed`) |

## Convenções

- Nome: `V<n>__descricao_curta.sql`.
- Migrações são **imutáveis** após aplicadas; para corrigir, crie a próxima versão.
- Prefira mudanças **aditivas** (facilita rollback de aplicação).
- **Ordem/gaps:** o `main` hoje aplica V1, V2, V4, V5. A V3 (notificações) está numa branch
  (`feat/notifications-v1`); o Flyway tolera o gap, mas mesclar a V3 **depois** da V4/V5 exige
  `spring.flyway.out-of-order=true` (ou mesclar notificações antes da v1.2).

## Usuários de teste (do seed)

| E-mail | Papel | Senha |
|--------|-------|-------|
| `ana@bookloop.dev` | USER | `senha12345` |
| `bruno@bookloop.dev` | USER | `senha12345` |
| `admin@bookloop.dev` | ADMIN | `senha12345` |

!!! danger "As migrações rodaram no RDS certo?"
    Sintoma clássico: **login retorna 500** porque a tabela `users` não existe no banco que a
    aplicação está usando. Cheque as variáveis (`DB_URL`, Flyway habilitado) e rode
    `SELECT email FROM users;`. Ver [Troubleshooting](../troubleshooting/index.md).
