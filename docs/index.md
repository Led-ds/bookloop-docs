---
title: BookLoop — Documentação Oficial
description: Portal oficial do BookLoop, a plataforma para compartilhamento responsável de conhecimento.
hide:
  - navigation
---

<div class="bl-hero" markdown>
# BookLoop

Plataforma para compartilhamento responsável de conhecimento. Os livros são o meio; o que
circula é o conhecimento.
</div>

Esta é a documentação de referência do BookLoop, mantida pelas equipes de produto, engenharia,
plataforma e operação. O conteúdo é versionado junto do código e publicado por CI — quando um
comportamento muda no produto, a página correspondente muda no mesmo pull request.

Se você é novo por aqui, comece pelo [Product Handbook](product/index.md) para entender o
problema e as regras de negócio, e depois pelo [Engineering Handbook](engineering/index.md) para
a arquitetura. Quem vai operar em produção deve ir direto para [Operação](operations/index.md) e
[Troubleshooting](troubleshooting/index.md).

## Seções

<div class="bl-grid" markdown>

<div class="bl-card" markdown>
### Product Handbook
Problema, mercado, personas, jornada e regras de negócio.
[Abrir](product/index.md)
</div>

<div class="bl-card" markdown>
### Engineering Handbook
Arquitetura C4, DDD, Clean & Hexagonal e as decisões (ADR).
[Abrir](engineering/index.md)
</div>

<div class="bl-card" markdown>
### Backend
Java 21, Spring Boot, Security/JWT, JPA/Flyway, OpenAPI.
[Abrir](backend/index.md)
</div>

<div class="bl-card" markdown>
### Frontend
React + Vite, Axios, estado, componentes e validação.
[Abrir](frontend/index.md)
</div>

<div class="bl-card" markdown>
### Cloud & Terraform
AWS (App Runner, RDS, Secrets, CloudWatch) e a infraestrutura como código.
[Abrir](aws/index.md)
</div>

<div class="bl-card" markdown>
### Operação
Runbooks, troubleshooting, logs e monitoramento.
[Abrir](operations/index.md)
</div>

</div>

## O ecossistema

O BookLoop é composto por quatro repositórios. Este portal documenta os três primeiros.

```mermaid
flowchart LR
    web[bookloop-web<br/>React + Vite] -->|HTTPS| api[bookloop-api<br/>Java 21 + Spring Boot]
    api -->|JDBC| db[(RDS PostgreSQL)]
    platform[bookloop-platform<br/>Terraform + AWS] -. provisiona .-> api
    platform -. provisiona .-> db
    docs[bookloop-docs<br/>este portal] -. documenta .-> web & api & platform
```

Convenções de escrita, glossário e o estado de cada seção estão em
[Manutenção da documentação](meta/manutencao.md).
