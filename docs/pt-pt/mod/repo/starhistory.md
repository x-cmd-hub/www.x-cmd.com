---
url: /pt-pt/mod/repo/starhistory.md
---
# x repo starhistory

Emite um TSV com o histórico de estrelas (date	count) no TTY e acrescenta-o a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv


::: tip
Em repositórios próprios: análise completa de stargazers, agrupamento por data de starredAt, índice máximo por data — recupera todo o histórico. Em repositórios de terceiros há um recurso alternativo automático: regista-se apenas a stargazer_count atual mais a data de hoje; execuções posteriores acumulam a série temporal.
:::

::: tip
Ficheiro ausente = modo de reconstrução; ficheiro presente = modo de acréscimo (obtém o stargazer_count atual e acrescenta uma linha para hoje). Vários acréscimos na mesma data mantêm o valor máximo.
:::


## Exemplos

Primeira execução: modo de reconstrução, análise completa de stargazers, grava todo o histórico no TTY e no ficheiro

```sh
x repo starhistory x-bash/repo
```

Execuções seguintes: modo de acréscimo, acrescenta uma linha com a stargazer_count de hoje

```sh
x repo starhistory x-bash/repo
```

Forçar a reconstrução (sobrescrever o ficheiro existente)

```sh
x repo starhistory --rebuild x-bash/repo
```

## Utilização

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--rebuild` | Forçar uma análise completa de stargazers e reconstruir o ficheiro (sobrescrevendo ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv); sem a flag, é usado o modo append |
| `-h` | Mostrar a ajuda de starhistory |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido |


### x repo starhistory id

Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido


- **Utilização**:

```sh
x repo starhistory id
```