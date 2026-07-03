---
title: Glossário (linguagem ubíqua)
description: Os termos do domínio BookLoop e o que significam.
tags: [meta, ddd]
---

# Glossário — linguagem ubíqua

Um conceito, um nome — no produto, no código e na documentação. Esta é a fonte da verdade dos
termos do domínio.

| Termo | Definição |
|-------|-----------|
| **Acervo** | Conjunto de livros de um dono, disponíveis (ou não) para empréstimo. |
| **Livro** (`Book`) | Item do acervo. Tem gênero, estado de conservação, status e visibilidade. |
| **Dono** | Usuário que cadastra um livro e decide sobre seus empréstimos. |
| **Leitor** | Usuário que solicita e toma um livro emprestado. |
| **Empréstimo** (`Rental`) | Vínculo entre um livro, um dono e um leitor, com prazo e termo. |
| **Termo de responsabilidade** | Aceite que formaliza o compromisso do leitor no empréstimo. |
| **Atraso** (`LATE`) | Estado do empréstimo cujo prazo expirou sem devolução. |
| **Penalidade** | Registro que reflete atrasos de um usuário; sinaliza confiança na rede. |
| **Catálogo** | Visão pública dos livros marcados como visíveis (`isPublic`). |
| **Perfil** (`Role`) | `USER` ou `ADMIN`. Define o que a pessoa pode fazer. |

## Siglas

ADR — Architecture Decision Record ·
DDD — Domain-Driven Design ·
DER — Diagrama Entidade-Relacionamento ·
IaC — Infrastructure as Code ·
JWT — JSON Web Token ·
LGPD — Lei Geral de Proteção de Dados ·
SPA — Single-Page Application.

!!! note "Por que isto importa"
    Divergência de vocabulário vira divergência de código. Quando o front chamava um gênero de
    `TECNOLOGIA` e o backend de `TECNICO`, o cadastro quebrava. Um glossário evita essa classe
    de bug.
