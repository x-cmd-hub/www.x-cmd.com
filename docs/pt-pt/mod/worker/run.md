---
url: /pt-pt/mod/worker/run.md
---
# x worker run

Iniciar um processo worker em segundo plano


::: tip
Tens um script de longa duração? Dá-lhe um nome com --name e executa-o em segundo plano; os logs são guardados automaticamente em runner.$name
:::


## Utilização

```sh
x worker run [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--ns` |  | Especificar o namespace |
| `--name` |  | Especificar o nome do worker |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--` | Separador entre as opções e o comando a executar |
