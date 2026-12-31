---
url: /pt-br/mod/repo/starhistory.md
---
# x repo starhistory

Emite um TSV com o histórico de estrelas (date	count) no TTY e o acrescenta a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv


::: tip
Em repositórios próprios: varredura completa de stargazers, agrupamento por data de starredAt, índice máximo por data — recupera todo o histórico. Em repositórios de terceiros há um recuo automático: registra-se apenas a stargazer_count atual mais a data de hoje; execuções posteriores acumulam a série temporal.
:::

::: tip
Arquivo ausente = modo de reconstrução; arquivo presente = modo de acréscimo (busca o stargazer_count atual e acrescenta uma linha para hoje). Vários acréscimos na mesma data mantêm o valor máximo.
:::


## Exemplo

Primeira execução: modo de reconstrução, varredura completa de stargazers, grava todo o histórico no TTY e no arquivo

```sh
x repo starhistory x-bash/repo
```

Execuções seguintes: modo de acréscimo, acrescenta uma linha com a stargazer_count de hoje

```sh
x repo starhistory x-bash/repo
```

Forçar a reconstrução (sobrescrever o arquivo existente)

```sh
x repo starhistory --rebuild x-bash/repo
```

## Uso

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--rebuild` | Forçar uma varredura completa de stargazers e reconstruir o arquivo (sobrescrevendo ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv); sem a flag, o modo append é usado |
| `-h` | Mostrar a ajuda de starhistory |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido |


### x repo starhistory id

Id do repositório (por exemplo, x-cmd/install); aceita owner/repo, gh/owner/repo, github.com/owner/repo; um @wtname final é removido


- **Uso**:

```sh
x repo starhistory id
```