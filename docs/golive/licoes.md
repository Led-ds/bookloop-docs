---
title: Lições aprendidas
description: O que os incidentes nos ensinaram.
tags: [golive]
---

# Lições aprendidas

## 1. Um handler genérico que não loga é um ponto cego

**Problema:** o login retornava `500 "Ocorreu um erro inesperado."` e o handler _catch-all_
**não registrava** a exceção — o stack trace nunca chegava ao CloudWatch.

**Correção:** o handler passou a logar a causa (`log.error(..., ex)`) mantendo a mensagem
genérica ao cliente. Diagnóstico virou questão de minutos.

**Lição:** *observabilidade não é opcional*. Erro engolido custa horas de depuração.

## 2. Validação clara economiza suporte

**Problema:** `400` ao cadastrar livro, sem pistas na tela — o campo `isbn` excedia 20
caracteres (dois ISBNs em um).

**Correção:** validação inline no front (obrigatórios, limites, contador com aviso), exibição das
mensagens que o **backend já devolvia** por campo, e resumo com foco no primeiro erro.

**Lição:** *o erro deve ensinar o usuário a corrigi-lo*. A verdade continua no servidor; o
cliente dá o feedback rápido.

## 3. Confirme que a migração rodou no banco certo

**Problema:** sintomas de "tabela inexistente" apontam para migrações não aplicadas no RDS-alvo
(ou `DB_URL` errado).

**Lição:** *trate infra e configuração como parte do deploy*; um checklist evita o susto.

!!! success "Resultado"
    Cada incidente virou melhoria permanente no código e neste portal. Ver
    [Troubleshooting](../troubleshooting/index.md).
