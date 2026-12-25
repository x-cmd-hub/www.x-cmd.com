---
url: /pt-pt/mod/qywx/listen.md
---
# x qywx listen

Escutar mensagens do WXwork via ligação longa WebSocket

## Exemplos

Iniciar a escuta (saída para stdout)

```sh
x qywx listen
```

Apresentar as mensagens em formato JSON

```sh
x qywx listen --json
```

Iniciar a escuta e guardar as mensagens em ficheiro

```sh
x qywx listen --fp
```

## Utilização

```sh
x qywx listen [FLAGS]
```

## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--fp` | Guardar as mensagens recebidas no ficheiro de dados |
| `--json` | Saída em formato JSON |
