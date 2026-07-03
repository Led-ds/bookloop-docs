---
title: Guia de estilo editorial
description: Como escrevemos a documentação do BookLoop.
tags: [meta]
---

# Guia de estilo editorial

Consistência de voz é o que faz páginas escritas por pessoas diferentes parecerem um só produto.
Estas são as convenções que seguimos. Quando em dúvida, prefira a versão mais curta e mais direta.

## Voz e tom

- Escreva para uma pessoa ocupada que precisa resolver algo. Direto, sem rodeio.
- Segunda pessoa ("você faz X"), presente do indicativo. Evite voz passiva quando a ativa serve.
- Explique o **porquê** das decisões, não só o "como". Contexto envelhece melhor que instrução.
- Sem hype. Não vendemos o produto para quem lê a documentação — ele já está aqui.

## O que evitar

- Superlativos e adjetivos empilhados ("robusto, escalável, moderno").
- Frases de efeito repetidas de página em página.
- Emoji em títulos. Ícones do tema, com parcimônia, quando agregam.
- Parágrafos longos. Quebre em listas, tabelas ou passos quando fizer sentido — mas não
  transforme todo texto em bullet.

## Caixas (admonitions)

Use com moderação. Uma caixa vale quando destaca algo que o leitor **não pode perder**:

- `note` — informação complementar.
- `tip` — atalho ou boa prática.
- `warning` — risco de errar se ignorar.
- `danger` — risco de causar dano (dados, segurança, produção).

Se uma página tem três caixas, provavelmente uma delas devia ser texto corrido.

## Diagramas

- Prefira **Mermaid** — versionável, revisável em diff. Evite imagens exportadas de ferramentas.
- Um diagrama deve caber na cabeça: se precisa de legenda longa, provavelmente são dois diagramas.

## Terminologia

Use os termos do [glossário](glossario.md). Um conceito, um nome. "Empréstimo" é `Rental`,
não "aluguel" nem "reserva".

## Estrutura de página

Não existe um molde obrigatório. Uma página de referência (tabela de endpoints) não se parece
com um caso de uso (narrativa) nem com um runbook (passos). Deixe o conteúdo escolher a forma.
