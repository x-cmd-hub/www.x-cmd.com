---
url: /pt-pt/mod/cron/history.md
---
# x cron history

Ver os detalhes de execução de uma tarefa cron (mostra a mais recente se o carimbo for omitido)

## Utilização

```sh
x cron history [OPTIONS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da tarefa |
| `#2` | Carimbo de data/hora de execução (unix epoch), omite para mostrar o mais recente |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (predefinição DEFAULT) |
