---
title: Manutenção da documentação
description: Quem mantém, com que cadência e sob quais critérios.
tags: [meta]
---

# Manutenção da documentação

Esta documentação é um produto, com donos e cadência de revisão. Não é um depósito de textos que
alguém escreveu uma vez.

## Donos por área

A responsabilidade segue o [`CODEOWNERS`](https://github.com/Led-ds/bookloop-docs/blob/main/.github/CODEOWNERS)
do repositório. Em resumo:

| Área | Responsável |
|------|-------------|
| Product Handbook, Casos de uso | Product Owner |
| Engineering Handbook, ADR, DDD | Arquitetura |
| Backend | Time de backend |
| Frontend | Time de frontend |
| Cloud, Terraform, DevOps | Plataforma / DevOps |
| Operação, Troubleshooting | Plantão / SRE |

## Cadência de revisão

- Toda mudança de comportamento do produto **acompanha** a atualização da página no mesmo PR.
- Revisão de rotina das seções críticas (Operação, Segurança, ADR) a cada release.
- ADRs não são editados após aceitos; uma decisão nova _supersede_ a anterior.

## Definição de pronto (PR de documentação)

Um PR de docs só entra quando:

- [ ] `mkdocs build --strict` passa (sem link quebrado).
- [ ] Segue o [guia de estilo](estilo.md).
- [ ] Termos do domínio conferem com o [glossário](glossario.md).
- [ ] Diagramas em Mermaid (versionáveis), não imagens exportadas.
- [ ] Revisado por alguém da área dona.

## Como a doc é publicada

Push na `main` dispara o workflow `docs.yml`, que builda com `--strict` e publica no GitHub
Pages. Build quebrado bloqueia o merge.
