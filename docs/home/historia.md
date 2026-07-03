---
title: História
description: De uma dor concreta a uma plataforma de conhecimento.
tags: [home]
---

# História

```mermaid
timeline
    title Linha do tempo do BookLoop
    Origem : Estantes cheias, livros parados : "E se emprestar fosse confiável?"
    Conceito : Livro como meio, conhecimento como fim : Termo + rastreabilidade
    v1.0 : bookloop-api + bookloop-web : Cadastro, catálogo, empréstimos
    Nuvem : bookloop-platform (Terraform + AWS) : Deploy reprodutível
    Portal : bookloop-docs : Documentação como código
```

O BookLoop nasceu de uma observação simples: **as pessoas gostam de emprestar livros, mas têm
medo de não recebê-los de volta.** O medo, não a falta de vontade, é o que trava a circulação
do conhecimento.

A primeira versão focou no essencial: cadastrar um acervo, torná-lo visível e permitir
empréstimos com um **termo de responsabilidade** e prazo. A partir daí, o ecossistema cresceu
para incluir infraestrutura reprodutível e este portal de documentação.

!!! info "Esta é uma história viva"
    A seção [Go Live](../golive/index.md) registra a linha do tempo real da subida em produção,
    os problemas encontrados e as lições aprendidas — inclusive os incidentes de _login 500_ e
    _400 no cadastro_ que renderam melhorias de observabilidade e de UX.
