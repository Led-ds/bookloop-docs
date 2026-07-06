# BookLoop — Casos de uso no frontend

Notificações e postagem de avaliações/comentários — e **em qual momento** cada etapa aparece para o usuário.

> Os diagramas abaixo estão em **Mermaid** (blocos ```mermaid```); renderizam no GitHub, no VS Code (extensão *Markdown Preview Mermaid*) e em viewers compatíveis.

---

## 1 · Notificações — ✅ já implementado no app

```mermaid
sequenceDiagram
    autonumber
    actor Ana as Ana (dona)
    participant API as Backend
    participant App as App do Bruno<br/>(header · sino)
    actor Bruno as Bruno (leitor)

    Ana->>API: POST /rentals/{id}/approve
    API-->>API: evento de domínio → cria<br/>Notification(dest=Bruno, RENTAL_APPROVED)

    Note over App,API: polling a cada 30s — só quando Bruno está logado
    App->>API: GET /notifications/unread-count
    API-->>App: count = 1
    Note over App: 🔔 badge do sino mostra “1”<br/>(sem recarregar a página)

    Bruno->>App: clica no sino
    App->>API: GET /notifications (lista)
    API-->>App: notificações
    Note over App: painel abre → “Ana aprovou seu<br/>pedido de O Hobbit · há 2 min”

    Bruno->>App: marcar como lida
    App->>API: POST /notifications/{id}/read
    API-->>App: ok → badge zera
```

### Quando aparece para o usuário

- **A — Badge no sino do header:** incrementa **automaticamente**, em até **30s** após o evento (polling), enquanto o usuário está logado no portal `/app`. Não precisa recarregar.
- **B — Painel de notificações:** abre **ao clicar no sino** (dropdown no header). Lista as últimas notificações com “há X min”, botão de marcar como lida (uma ou todas) e estado vazio.
- **C — Gatilho:** a notificação nasce de um **evento de aluguel** (solicitou, aprovou, rejeitou, devolveu…) causado por **outra pessoa**. O leitor não faz nada para recebê-la.

---

## 2 · Avaliação & comentário — 🧩 Fatia 2 (backend pronto, UI a construir)

```mermaid
sequenceDiagram
    autonumber
    actor Bruno as Bruno (leitor)
    participant App as App do Bruno
    participant API as Backend
    participant Pub as Vitrine pública<br/>(landing · detalhe · perfil)

    Note over App,API: pré-condição — aluguel já está RETURNED (Bruno devolveu)
    App->>API: GET /reviews/pending
    API-->>App: [aluguel: podeAvaliarLivro=✔, podeAvaliarPessoa=✔ (Ana)]
    Note over App: em “Meus aluguéis”, o card devolvido<br/>ganha um CTA “Avaliar”

    Bruno->>App: clica “Avaliar”
    Note over App: abre formulário<br/>⭐ StarRating (1–5) + comentário (≤150)

    Bruno->>App: escolhe 5★ + comentário → enviar
    App->>API: POST /reviews {type:BOOK, rentalId, rating, comment}
    App->>API: POST /reviews {type:USER, targetUserId:Ana, rating, comment}
    API-->>API: valida (RETURNED, participante, sem duplicata,<br/>sem auto-avaliação) → salva → recalcula média
    API-->>App: 201 Created
    Note over App: toast “Avaliação registrada” ·<br/>o CTA some (pending atualiza)

    App->>Pub: (leitura) GET /public/books/{id}/reviews<br/>GET /public/users/{id}/reviews · GET /public/home
    Pub-->>Bruno: comentário publicado + nota (★) atualizada
```

### Quando aparece para o usuário

- **A — CTA “Avaliar”:** surge **depois de uma devolução**, ao entrar em **“Meus aluguéis”** / **“Empréstimos”**. Vem do `GET /reviews/pending`, que diz o que ainda falta avaliar (o livro e/ou a contraparte).
- **B — Formulário de avaliação:** abre **ao clicar em “Avaliar”**: seleção de **1–5 estrelas** + **comentário de até 150 caracteres** (opcional). Envia com `POST /reviews`.
- **C — Comentário publicado:** **imediatamente após enviar**, aparece na **página do livro**, no **perfil da pessoa avaliada** e no mural **“Vozes da comunidade”** da landing; a **nota (★)** do livro e da pessoa é recalculada.
- **D — Leitura (qualquer visitante):** os comentários e notas são **públicos** — aparecem sem login no detalhe do livro, nos perfis e na vitrine (top leitores + média geral).

---

## Em resumo

| | Notificação | Avaliação / comentário |
|---|---|---|
| **Natureza** | 🔁 Passiva — chega sozinha | ✍️ Ativa — exige ação do usuário |
| **Gatilho** | Evento de aluguel de **outra pessoa** | Aluguel **RETURNED** (devolvido) |
| **Onde aparece** | Sino no header do `/app` | CTA em “Meus aluguéis” → formulário |
| **Frequência** | Sempre que há evento | **1 vez por direção**, por aluguel |
| **Visibilidade** | Privada (do destinatário) | **Pública** (livro, perfil, vitrine) |
| **Status hoje** | ✅ no app | 🧩 planejado (Fatia 2) |