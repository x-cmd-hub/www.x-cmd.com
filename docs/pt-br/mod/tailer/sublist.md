---
url: /pt-br/mod/tailer/sublist.md
---
# x tailer sublist

Listar todos os assinantes

## Exemplo

Exemplo: listar todos os assinantes

```sh
x tailer sublist /tmp/subscriptions
```

Exemplo: mostrar apenas assinantes únicos

```sh
x tailer sublist --once /tmp/subscriptions
```

Exemplo: mostrar apenas assinantes permanentes

```sh
x tailer sublist --always /tmp/subscriptions
```

## Uso

```sh
x tailer sublist [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório de assinaturas |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--once` | Mostrar apenas assinantes únicos |
| `--always` | Mostrar apenas assinantes permanentes |
