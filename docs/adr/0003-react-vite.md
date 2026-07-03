---
title: ADR-0003 — React + Vite
tags: [adr]
---

# ADR-0003: React + Vite no frontend

- **Status:** Aceito · **Data:** 2026-01-01

## Contexto
Precisamos de uma SPA produtiva, tipada e com bom DX.

## Decisão
**React 19 + TypeScript**, empacotado por **Vite**; TanStack Query + Zustand + Axios.

## Alternativas
- **Next.js:** SSR não é necessário para o produto atual (YAGNI).
- **Angular/Vue:** válidos; React reflete a experiência do time.

## Consequências
- (+) Build rápido, tipagem forte, ecossistema.
- (−) Escolhas de estado ficam a cargo do time (documentadas no handbook).
