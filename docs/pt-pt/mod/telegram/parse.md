---
url: /pt-pt/mod/telegram/parse.md
---
# x telegram parse

Analisar mensagens do Telegram e descarregar automaticamente os ficheiros multimédia

## Exemplos

Analisar os registos de mensagens da linha 1 a 10 para o chat -967810017

```sh
x telegram parse -967810017 1:10
```

Analisar os registos de mensagens a partir da linha 5 para o chat -967810017

```sh
x telegram parse -967810017 5
```

## Utilização

```sh
x telegram parse <#1> <#2>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do chat do Telegram ou ID do canal |
| `#2` | Intervalo de linhas de mensagens, no formato start:end ou start |
