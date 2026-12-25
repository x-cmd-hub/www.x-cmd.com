---
url: /pt-pt/mod/tailer/sub.md
---
# x tailer sub

Subscrever uma fila de mensagens

## Exemplos

Exemplo: subscrever a fila mymq

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Exemplo: subscrever uma única vez a fila mymq

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## Utilização

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório de subscrições |
| `#2` | Nome do subscritor |
| `#3` | Caminho da pasta da fila de mensagens |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--once` | Subscrição única, cancelada automaticamente após publicar |
