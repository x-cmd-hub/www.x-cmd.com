---
url: /pt-pt/mod/tailer/pub.md
---
# x tailer pub

Publicar uma mensagem para todos os subscritores

## Exemplos

Exemplo: publicar uma mensagem para todos os subscritores

```sh
x tailer pub /tmp/subscriptions "hello world"
```

Exemplo: publicar apenas para subscritores únicos

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## Utilização

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do diretório de subscrições |
| `#2` | Mensagem a publicar (não deve conter quebras de linha) |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--once` | Publicar apenas para subscritores únicos |
