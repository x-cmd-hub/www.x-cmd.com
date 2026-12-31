---
url: /pt-br/mod/cron/add.md
---
# x cron add

Adicionar uma tarefa cron


::: tip
Não tem certeza se sua expressão cron está correta? Teste-a primeiro com x cron match
:::


## Uso

```sh
x cron add [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Expressão de tempo cron (min hora dia mês dia da semana) |
| `#2` | Comando a executar |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (padrão DEFAULT) |
| `--name` |  | Especificar o nome da tarefa (deve ser único) |
| `--desc` |  | Descrição da tarefa |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--once` | Executar apenas uma vez, remover automaticamente após a execução |
