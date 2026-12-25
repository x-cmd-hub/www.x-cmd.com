---
url: /pt-pt/mod/feishu/parse.md
---
# x feishu parse

Analisar as mensagens do Feishu e descarregar automaticamente os ficheiros multimédia

## Exemplos

Analisar os registos de mensagens da linha 1 à 10 do chat oc_xxxxx

```sh
x feishu bot parse oc_xxxxx 1:10
```

Analisar os registos de mensagens a partir da linha 5 do chat oc_xxxxx

```sh
x feishu bot parse oc_xxxxx 5
```

## Utilização

```sh
x feishu parse <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do chat do Feishu ou ID da conversa |
| `#2` | Intervalo de linhas das mensagens, no formato start:end ou start |
