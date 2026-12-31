---
url: /pt-br/mod/worker/run.md
---
# x worker run

Iniciar um processo worker em segundo plano


::: tip
Tem um script de longa duração? Dê a ele um nome com --name e execute em segundo plano; os logs são salvos automaticamente em runner.$name
:::


## Uso

```sh
x worker run [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace |
| `--name` |  | Especificar o nome do worker |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--` | Separador entre as opções e o comando a executar |
