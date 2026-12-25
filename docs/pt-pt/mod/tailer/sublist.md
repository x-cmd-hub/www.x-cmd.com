---
url: /pt-pt/mod/tailer/sublist.md
---
# x tailer sublist

Listar todos os subscritores

## Exemplos

Exemplo: listar todos os subscritores

```sh
x tailer sublist /tmp/subscriptions
```

Exemplo: mostrar apenas subscritores únicos

```sh
x tailer sublist --once /tmp/subscriptions
```

Exemplo: mostrar apenas subscritores permanentes

```sh
x tailer sublist --always /tmp/subscriptions
```

## Utilização

```sh
x tailer sublist [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório de subscrições |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--once` | Mostrar apenas subscritores únicos |
| `--always` | Mostrar apenas subscritores permanentes |
