---
url: /pt-pt/mod/tailer/unsub.md
---
# x tailer unsub

Cancelar a subscrição de uma fila de mensagens

## Exemplos

Exemplo: cancelar a subscrição de mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Exemplo: cancelar a subscrição única de mymq

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## Utilização

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório de subscrições |
| `#2` | Nome do subscritor |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--once` | Cancelar uma subscrição única |
