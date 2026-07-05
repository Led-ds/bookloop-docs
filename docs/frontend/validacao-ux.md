---
title: Validação & UX
description: Erros claros, contadores e acessibilidade no formulário.
tags: [frontend, ux]
---

# Validação & UX de formulários

Formulário com erro genérico é atrito. O BookLoop adota práticas de mercado (design system do
GOV.UK, Stripe) para tornar o erro **útil**.

## O que fazemos

- **Erro inline por campo**, exibido só depois de o campo ser tocado ou o envio ser tentado.
- **Contador de caracteres** com semáforo: **âmbar** ao chegar a 90% do limite, **vermelho** ao
  exceder — mensagem "Máximo de X caracteres — você excedeu em N.".
- **Mensagens do backend por campo**: o envelope `ApiResponse` traz um mapa `{ campo: mensagem }`
  em `data`; o front exibe cada uma no campo certo.
- **Resumo de erros no topo** com foco no primeiro campo inválido (acessível: `role=alert`,
  `aria-invalid`, `aria-describedby`).
- **Rótulos legíveis** em selects (ex.: "Não-ficção" em vez de `NAO_FICCAO`).
- **`trim()`** antes de enviar (remove espaços/tabs acidentais).
- **Badges de status** consistentes e semânticos, sem misturar livro e aluguel: livro
  (Disponível/Reservado/Alugado) e aluguel (Pendente/Aprovado/Ativo/Devolvido/Atrasado/Recusado).
- **Estados vazios elegantes** no perfil (abas Meus livros/Alugados/Histórico/Penalidades) e em
  listas sem dados — nunca uma tela quebrada.

```mermaid
flowchart TD
    edit[Usuário digita] --> live{Passou do limite?}
    live -- 90% --> warn[Contador âmbar]
    live -- excedeu --> err[Contador vermelho + bloqueia envio]
    submit[Clica enviar] --> check{Válido?}
    check -- não --> focus[Resumo no topo + foca 1º erro]
    check -- sim --> trim[trim + POST] --> ok[201]
```

!!! warning "Regras espelham o backend"
    Limites do cliente (título 200, autor 160, ISBN 20, descrição 2000) **espelham** os DTOs do
    backend. Mudou o `@Size` lá? Atualize aqui. A validação do servidor continua sendo a fonte
    da verdade; a do cliente é feedback rápido.
