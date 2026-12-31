---
url: /pt-br/mod/weixin/parse.md
---
# x weixin parse

Analisar mensagens do WeChat, baixando e descriptografando automaticamente os arquivos de mídia

## Exemplo

Analisar os registros de mensagens da linha 1 à 10

```sh
x weixin parse 1:10
```

Analisar os registros de mensagens a partir da linha 5

```sh
x weixin parse 5
```

## Uso

```sh
x weixin parse <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Intervalo de linhas de mensagens, no formato start:end ou start |
