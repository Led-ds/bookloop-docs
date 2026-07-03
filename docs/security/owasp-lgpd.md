---
title: OWASP & LGPD
description: Riscos comuns e proteção de dados pessoais.
tags: [seguranca, lgpd]
---

# OWASP & LGPD

## OWASP Top 10 — como endereçamos

| Risco | Mitigação no BookLoop |
|-------|-----------------------|
| Broken Access Control | Autorização por dono/`ADMIN`; 401/403 corretos |
| Cryptographic Failures | BCrypt para senhas; HTTPS; segredos gerenciados |
| Injection | JPA parametrizado; validação de entrada |
| Security Misconfiguration | IaC revisada; sem recursos públicos por padrão |
| Vulnerable Components | Atualização de dependências; scan (evolução v1.x) |
| Identification & Auth Failures | JWT com expiração; refresh revogável (evolução) |

## LGPD

- **Minimização**: coletamos apenas o necessário (nome, e-mail, perfil).
- **Transparência**: o usuário sabe o que é público (livros marcados) e o que é privado.
- **Segurança**: dados pessoais em banco privado e criptografado.

!!! note "Em evolução :material-progress-clock:"
    Fluxos de titular de dados (exportação/remoção) e política de retenção serão detalhados na
    documentação **v1.1**.
