---
url: /pt-pt/mod/weixin/parse.md
---
# x weixin parse

Analisar mensagens do WeChat, descarregando e decifrando automaticamente os ficheiros multimédia

## Exemplos

Analisar os registos de mensagens da linha 1 à 10

```sh
x weixin parse 1:10
```

Analisar os registos de mensagens a partir da linha 5

```sh
x weixin parse 5
```

## Utilização

```sh
x weixin parse <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Intervalo de linhas de mensagens, no formato start:end ou start |
