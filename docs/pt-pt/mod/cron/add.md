---
url: /pt-pt/mod/cron/add.md
---
# x cron add

Adicionar uma tarefa cron


::: tip
Não tens a certeza se a tua expressão cron está correta? Testa-a primeiro com x cron match
:::


## Utilização

```sh
x cron add [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Expressão de tempo cron (min hora dia mês dia da semana) |
| `#2` | Comando a executar |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (predefinição DEFAULT) |
| `--name` |  | Especificar o nome da tarefa (deve ser único) |
| `--desc` |  | Descrição da tarefa |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--once` | Executar apenas uma vez, remover automaticamente após a execução |
