---
title: Linha do tempo
description: Marcos da ida à produção.
tags: [golive]
---

# Linha do tempo do Go Live

```mermaid
timeline
    title Subida em produção — BookLoop
    Preparação : Imagens no registry : Infra provisionada (Terraform)
    1ª subida : Front e back públicos na AWS : Health OK
    Incidente 1 : Login retorna 500 : Causa oculta pelo handler genérico
    Correção 1 : Handler passa a logar stack trace : Diagnóstico via CloudWatch
    Incidente 2 : 400 ao cadastrar livro : ISBN acima do limite
    Correção 2 : Validação & UX no formulário : Mensagens claras por campo
    Estabilização : Incremento 1.1 : Correções e observabilidade
```

!!! info "Em evolução :material-progress-clock:"
    Datas e métricas detalhadas (tempo de deploy, MTTR) serão consolidadas na documentação
    **v1.1**, à medida que a operação amadurece.
