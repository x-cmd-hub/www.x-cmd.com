---
url: /pt-pt/mod/cron/ls.md
---
# x cron ls

Listar todas as tarefas do namespace atual (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd)


::: tip
Saída TSV, compatível com pipe; combina com x cron ls &#124; grep para filtrar tarefas
:::


## Utilização

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (predefinição DEFAULT) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--tsv` | Saída no formato TSV |
| `--auto` | Detetar automaticamente o formato de saída |
