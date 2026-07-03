---
title: Arquitetura (C4)
description: Visão de contexto do BookLoop pelo modelo C4.
tags: [engenharia, arquitetura]
---

# Arquitetura — Modelo C4

Usamos o [modelo C4](https://c4model.com/) para descrever a arquitetura em níveis. Aqui, o
**nível 1 (contexto)**; o [nível 2 (contêineres)](containers.md) tem sua própria página.

## Nível 1 — Contexto

```mermaid
C4Context
    title Contexto do sistema — BookLoop
    Person(reader, "Leitor", "Busca e toma livros emprestados")
    Person(owner, "Dono", "Cadastra livros e aprova empréstimos")
    System(bookloop, "BookLoop", "Plataforma de compartilhamento responsável de conhecimento")
    System_Ext(email, "E-mail (futuro)", "Notificações")
    Rel(reader, bookloop, "Usa", "HTTPS")
    Rel(owner, bookloop, "Usa", "HTTPS")
    Rel(bookloop, email, "Notifica (roadmap)", "SMTP")
```

## Por que C4

Diagramas de "caixinhas" costumam envelhecer e mentir. O C4 dá **níveis de zoom** consistentes,
versionáveis em Mermaid, que qualquer pessoa nova consegue seguir do macro ao detalhe.

!!! info "Próximos níveis"
    - **Contêineres** — web, api, banco. [Ver](containers.md)
    - **Componentes / Código** — aprofundados em **v1.1** (:material-progress-clock: em evolução),
      onde detalhamos pacotes e componentes internos do backend.
