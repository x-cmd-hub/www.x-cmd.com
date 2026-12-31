---
url: /pt-br/mod/tailer/pub.md
---
# x tailer pub

Publicar uma mensagem para todos os assinantes

## Exemplo

Exemplo: publicar uma mensagem para todos os assinantes

```sh
x tailer pub /tmp/subscriptions "hello world"
```

Exemplo: publicar apenas para assinantes únicos

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## Uso

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório de assinaturas |
| `#2` | Mensagem a publicar (não deve conter quebras de linha) |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--once` | Publicar apenas para assinantes únicos |
