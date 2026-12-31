---
url: /pt-br/mod/tailer/sub.md
---
# x tailer sub

Assinar uma fila de mensagens

## Exemplo

Exemplo: assinar a fila mymq

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Exemplo: assinar uma única vez a fila mymq

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## Uso

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório de assinaturas |
| `#2` | Nome do assinante |
| `#3` | Caminho da pasta da fila de mensagens |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--once` | Assinatura única, cancelada automaticamente após publicar |
