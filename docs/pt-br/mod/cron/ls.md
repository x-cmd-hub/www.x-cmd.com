---
url: /pt-br/mod/cron/ls.md
---
# x cron ls

Listar todas as tarefas do namespace atual (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd)


::: tip
Saída TSV, compatível com pipe; combine com x cron ls &#124; grep para filtrar tarefas
:::


## Uso

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (padrão DEFAULT) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--tsv` | Saída no formato TSV |
| `--auto` | Detectar automaticamente o formato de saída |
