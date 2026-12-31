---
url: /pt-br/mod/cron/history.md
---
# x cron history

Ver os detalhes de execução de uma tarefa cron (mostra a mais recente se o carimbo for omitido)

## Uso

```sh
x cron history [OPTIONS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da tarefa |
| `#2` | Carimbo de data/hora de execução (unix epoch), omita para mostrar o mais recente |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (padrão DEFAULT) |
