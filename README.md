# bookloop-docs

Portal oficial de documentação do **BookLoop** — a plataforma para **compartilhamento
responsável de conhecimento**. Construído com [MkDocs](https://www.mkdocs.org/) +
[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), tratado **como código**:
versionado, revisado e publicado via CI no GitHub Pages.

> O BookLoop não é um sistema de livros. Os livros são o **meio**; o **conhecimento** é o protagonista.

## Ecossistema

| Repositório | Papel |
|-------------|-------|
| [`bookloop-api`](https://github.com/Led-ds/bookloop-api) | Backend — Java 21 + Spring Boot |
| [`bookloop-web`](https://github.com/Led-ds/bookloop-web) | Frontend — React + Vite |
| `bookloop-platform` | Infraestrutura — Terraform + AWS |
| **`bookloop-docs`** | **Documentação oficial (este repositório)** |

## Rodando localmente

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve          # http://127.0.0.1:8000
mkdocs build          # gera o site estático em ./site
```

## Publicação

O push na branch `main` dispara o workflow `.github/workflows/docs.yml`, que builda e publica
no **GitHub Pages**. Para versionar a documentação por release, use [mike](https://github.com/jimporter/mike).

## Como contribuir

Leia o [CONTRIBUTING.md](CONTRIBUTING.md) e o [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
Documentação é parte do produto — trate um PR de docs com o mesmo cuidado de um PR de código.

## Licença

Conteúdo sob [CC BY 4.0](LICENSE).
