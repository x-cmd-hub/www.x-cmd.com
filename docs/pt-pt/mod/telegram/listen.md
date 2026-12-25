---
url: /pt-pt/mod/telegram/listen.md
---
# x telegram listen

Sondagem longa de mensagens do Telegram

## Exemplos

Iniciar o ouvinte de sondagem longa de mensagens do Telegram

```sh
x telegram listen
```

Iniciar o ouvinte e guardar as mensagens no ficheiro de dados

```sh
x telegram listen --fp
```

Apresentar as mensagens em formato JSON

```sh
x telegram listen --json
```

## Utilização

```sh
x telegram listen [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--fp` | Guardar as mensagens recebidas no ficheiro de dados |
| `--json` | Apresentar as mensagens em formato JSON |
| `--timeout` | Tempo limite em segundos |
| `--offset` | Offset inicial |
