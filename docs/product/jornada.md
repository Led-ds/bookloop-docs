---
title: Jornada do usuário
description: Do primeiro acesso ao empréstimo concluído.
tags: [produto]
---

# Jornada do usuário

```mermaid
journey
    title Jornada — do acesso ao livro na mão
    section Descobrir
      Acessa o catálogo: 4: Bruno
      Busca por título/gênero: 5: Bruno
    section Solicitar
      Cria conta / entra: 3: Bruno
      Solicita empréstimo: 5: Bruno
      Aceita o termo: 4: Bruno
    section Combinar
      Dono recebe a solicitação: 4: Ana
      Aprova: 5: Ana
    section Concluir
      Retirada e leitura: 5: Bruno
      Devolução no prazo: 4: Bruno
      Histórico atualizado: 5: Ana, Bruno
```

## O que acontece depois

Concluído o ciclo, ambos ganham **histórico**. A confiança acumulada reduz a fricção do próximo
empréstimo — o efeito de rede que faz o conhecimento circular mais.

!!! warning "Pontos de atrito conhecidos"
    - **Cadastro de livro com erro de validação** — resolvido com validação inline e mensagens
      claras (ver [Frontend  Validação & UX](../frontend/validacao-ux.md)).
    - **Falhas de login** — endurecemos a observabilidade no backend (ver [Go Live](../golive/licoes.md)).
