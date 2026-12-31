---
url: /pt-br/mod/qywx/listen.md
---
# x qywx listen

Ouvir mensagens do WXwork via conexão longa WebSocket

## Exemplo

Iniciar a escuta (saída para stdout)

```sh
x qywx listen
```

Exibir as mensagens em formato JSON

```sh
x qywx listen --json
```

Iniciar a escuta e salvar as mensagens em arquivo

```sh
x qywx listen --fp
```

## Uso

```sh
x qywx listen [FLAGS]
```

## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--fp` | Salvar as mensagens recebidas no arquivo de dados |
| `--json` | Saída em formato JSON |
