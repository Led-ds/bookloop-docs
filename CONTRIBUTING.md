# Contribuindo com a documentação

Documentação é **código**. Um PR de docs passa pelo mesmo rito de um PR de software.

## Fluxo

1. Crie uma branch: `docs/<assunto-curto>`.
2. Rode `mkdocs serve` e valide localmente (sem warnings de links quebrados).
3. Abra PR pequeno e objetivo; descreva o **porquê** da mudança.
4. CI verde (build do MkDocs) + 1 revisão.

## Estilo

- Responda sempre: **Por quê? Como? Quando? Quem? O que acontece depois?**
- Evite paredões de texto. Use boxes (`!!! note`, `!!! tip`, `!!! warning`), listas e diagramas.
- Prefira **Mermaid** a imagens binárias (versionável em diff).
- Um assunto ainda não aprofundado? Marque com um box "Em evolução" apontando a versão futura.
- Conventional Commits: `docs(escopo): descrição`.

## Convenções de arquivos

- Um `index.md` por seção como porta de entrada.
- ADRs em `docs/adr/NNNN-titulo.md` (formato MADR-lite).
- Imagens em `docs/images`, diagramas em `docs/diagrams`, capturas em `docs/screenshots`.
