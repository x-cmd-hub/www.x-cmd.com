---
url: /pt-pt/mod/cron/run.md
---
# x cron run

Executar o daemon cron em primeiro plano (loop, verifica e executa as tarefas correspondentes a cada minuto)


::: tip
Para depurar, o primeiro plano mostra a saída em tempo real; para produção usa x cron service start
:::


## Utilização

```sh
x cron run [OPTIONS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (predefinição DEFAULT) |
| `--fp` |  | Especificar o caminho do diretório da lista de tarefas |
