---
url: /pt-pt/mod/cron/rm.md
---
# x cron rm

Remover uma tarefa por nome


::: tip
Queres confirmar antes de remover? Verifica primeiro com x cron ls
:::


## Utilização

```sh
x cron rm [OPTIONS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da tarefa (sintaxe posicional antiga, é preferível --name) |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (predefinição DEFAULT) |
| `--name` |  | Nome da tarefa |
