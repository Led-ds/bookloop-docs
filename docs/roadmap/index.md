---
title: Roadmap
description: Para onde o BookLoop caminha.
tags: [roadmap]
---

# Roadmap

O roadmap é um **guia de intenção**, não um contrato. Reflete a filosofia: fazer o conhecimento
circular com responsabilidade, com evolução incremental.

```mermaid
gantt
    title Evolução do BookLoop
    dateFormat  YYYY-MM
    axisFormat  %Y-%m
    section Produto
    v1.0 Núcleo (cadastro, catálogo, empréstimo)   :done, 2026-01, 2026-07
    v1.1 Estabilização + UX + observabilidade      :done, 2026-07, 2026-07
    v1.2 Status, perfil, Home pública, edição      :active, 2026-07, 2026-08
    v2.0 Notificações (e-mail) e eventos           :2026-09, 2027-01
    v3.0 Comunidades e reputação                   :2027-01, 2027-06
    section Infra
    ECS Express Mode (substituir App Runner)       :2026-07, 2026-10
```

## Versões

=== "v1.0 — Núcleo"
    Cadastro de livros, catálogo, empréstimos com termo, autenticação JWT, deploy na AWS.

=== "v1.1 — Estabilização"
    Observabilidade (logging no backend), **validação & UX** no front, correções (incremento
    1.1), scan de dependências/imagem no CI, **módulo ECS Express Mode** (ver [ADR-0007](../adr/0007-app-runner.md)).

=== "v1.2 — Status, perfil e Home"
    Padronização de status (`RESERVED`/`OVERDUE`), **perfil** estruturado (`GET`/`PUT /users/me`),
    **Home pública** (`/public/home`) com redesenho da landing, e **edição de livro**
    (`PUT /books/{id}`). Notificações **in-app** já entregues (backend + sino no front).

=== "v2.0 — Eventos"
    Publicação real de **eventos de domínio**, notificações por **e-mail**, histórico enriquecido.
    (As notificações in-app já existem desde a v1.x.)

=== "v3.0 — Comunidades"
    Grupos/comunidades, reputação e confiança, curadoria coletiva do acervo.

Cada release do produto gera uma versão desta documentação. O estado de cada seção — o que já
está estável e o que ainda virá — fica registrado em [Status da documentação](../meta/status.md).
