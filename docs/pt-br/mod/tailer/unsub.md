---
url: /pt-br/mod/tailer/unsub.md
---
# x tailer unsub

Cancelar a inscrição de uma fila de mensagens

## Exemplo

Exemplo: cancelar a assinatura de mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Exemplo: cancelar a assinatura única de mymq

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## Uso

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório de assinaturas |
| `#2` | Nome do assinante |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--once` | Cancelar uma assinatura única |
