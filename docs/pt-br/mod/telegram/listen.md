---
url: /pt-br/mod/telegram/listen.md
---
# x telegram listen

Sondagem longa de mensagens do Telegram

## Exemplo

Iniciar o ouvinte de sondagem longa de mensagens do Telegram

```sh
x telegram listen
```

Iniciar o ouvinte e salvar as mensagens no arquivo de dados

```sh
x telegram listen --fp
```

Exibir as mensagens em formato JSON

```sh
x telegram listen --json
```

## Uso

```sh
x telegram listen [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--fp` | Salvar as mensagens recebidas no arquivo de dados |
| `--json` | Exibir as mensagens em formato JSON |
| `--timeout` | Tempo limite em segundos |
| `--offset` | Offset inicial |
