---
url: /pt-pt/mod/repo/pulse.md
---
# x repo pulse

Emite um TSV de instantâneo de métricas com 9 colunas (date	release	mergedPR	openPR	closedIssue	openIssue	commit	pullRequest	issue) em 53 datas de agrupamento históricas (10 anuais + 12 mensais + 31 diárias) no TTY e acrescenta-o a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/pulse.tsv


::: tip
Em relação ao `x repo card`: o placar produz deltas por janela (por exemplo, PRs adicionados nos últimos 30 dias); o pulse produz instantâneos pontuais em datas históricas. card = delta, pulse = série.
:::

::: tip
Funciona em qualquer repositório (não é preciso ser o proprietário). O GraphQL é dividido em 6 idas e voltas (4 grupos de pesquisa + metadata); uma reconstrução equivale a cerca de 6 chamadas HTTP. O modo de acréscimo emite apenas a linha de hoje.
:::

::: tip
A coluna `commit` é hoje um marcador de 0 (a obtenção de /stats/commit_activity foi adiada nesta refatorização). Uma história separada irá ligá-la.
:::

::: tip
Ficheiro ausente = modo de reconstrução; ficheiro presente = modo de acréscimo. Voltar a acrescentar a mesma data mantém a linha existente (sem duplicados).
:::


## Exemplos

Primeira execução: modo de reconstrução, grava 53 instantâneos de datas de agrupamento

```sh
x repo pulse x-bash/repo
```

Execuções seguintes: modo de acréscimo, acrescenta uma linha com o instantâneo de hoje

```sh
x repo pulse x-bash/repo
```

Funciona também em repositórios de terceiros: os instantâneos são derivados dos deltas da API de pesquisa

```sh
x repo pulse BurntSushi/ripgrep
```

## Utilização

```sh
x repo pulse [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-h` | Mostrar a ajuda de pulse |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x repo pulse id](#x-repo-pulse-id) | Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido |


### x repo pulse id

Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido


- **Utilização**:

```sh
x repo pulse id
```