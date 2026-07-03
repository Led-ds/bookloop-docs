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
    v1.1 Estabilização + UX + observabilidade      :active, 2026-07, 2026-09
    v2.0 Notificações e eventos                    :2026-09, 2027-01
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

=== "v2.0 — Eventos"
    Publicação real de **eventos de domínio**, notificações (e-mail), histórico enriquecido.

=== "v3.0 — Comunidades"
    Grupos/comunidades, reputação e confiança, curadoria coletiva do acervo.

Cada release do produto gera uma versão desta documentação. O estado de cada seção — o que já
está estável e o que ainda virá — fica registrado em [Status da documentação](../meta/status.md).
