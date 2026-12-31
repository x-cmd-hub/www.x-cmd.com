---
url: /pt-br/mod/cron/run.md
---
# x cron run

Executar o daemon cron em primeiro plano (loop, verifica e executa as tarefas correspondentes a cada minuto)


::: tip
Para depurar, o primeiro plano mostra a saída em tempo real; para produção use x cron service start
:::


## Uso

```sh
x cron run [OPTIONS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace (padrão DEFAULT) |
| `--fp` |  | Especificar o caminho do diretório da lista de tarefas |
