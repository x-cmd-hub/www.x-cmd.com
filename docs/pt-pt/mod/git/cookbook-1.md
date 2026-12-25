---
url: /pt-pt/mod/git/cookbook-1.md
---

# x git - ferramenta de melhoramento do comando Git

Como desenvolvedor, tu trabalhas com Git todo dia? O `x git` acrescenta uma série de recursos práticos sobre o Git nativo, deixando o teu fluxo de trabalho com Git mais eficiente.

## Início rápido

```sh
x git status          # Ver o status
x git br              # Ver as branches
x git lg              # Ver o histórico de commits
```

## Aprimoramentos das operações comuns

Diz adeus às operações tediosas do Git:

::::ul
:::li `x git undo`
Desfaz a última operação, seja ela de staging ou de commit, com um rollback fácil
:::

:::li `x git recent`
Vê as branches acedidas recentemente para trocar de branch rápido
:::

:::li `x git clean`
Limpa ficheiros não rastreados, com suporte a seleção interativa
:::
::::

## Operações interativas

Seleção interativa com o fzf:

```sh
x git add -p          # Staging interativo
x git br fz           # Seleção interativa de branch
x git checkout fz     # Checkout interativo
```

## Modelos de commit

Padronize as mensagens de commit, começando por modelos:

```sh
x git commit          # Commitar usando o modelo
x git cm "fix: bug"   # Commit rápido
```

## Logs aprimorados

Vê um histórico de commits mais intuitivo:

```sh
x git lg
```

## Referência de aliases

| Comando | Descrição |
|---------|-------------|
| `x git st` | status |
| `x git br` | branch |
| `x git co` | checkout |
| `x git lg` | log melhorado |

::: tip
O `x git` é totalmente compatível com os comandos nativos do Git. Tu podes escolher livremente entre usar os recursos aprimorados ou os comandos nativos.
:::
