---
title: Segurança
description: Como protegemos usuários e dados.
tags: [seguranca]
---

# Segurança

Segurança é transversal (DevSecOps): parte da esteira, não etapa final.

## Camadas

| Camada | Medida |
|--------|--------|
| Autenticação | JWT stateless, senhas com BCrypt |
| Autorização | Rotas protegidas; 401 vs 403 explícitos |
| Sessão | Refresh token com renovação transparente |
| Rede | Banco privado, SG restrito, IAM mínimo |
| Segredos | Secrets Manager; nada em código |
| Transporte | HTTPS gerenciado (App Runner) |

Ver [OWASP & LGPD](owasp-lgpd.md).

!!! danger "Segredos nunca no chat, no código ou no commit"
    Tokens e credenciais expostos devem ser **revogados imediatamente** e rotacionados. Essa
    regra é cultural, não apenas técnica.
