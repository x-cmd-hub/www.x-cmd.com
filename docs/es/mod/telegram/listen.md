---
url: /es/mod/telegram/listen.md
---
# x telegram listen

Sondeo largo de mensajes de Telegram

## Ejemplos

Iniciar el escucha de sondeo largo de mensajes de Telegram

```sh
x telegram listen
```

Iniciar el escucha y guardar los mensajes en el archivo de datos

```sh
x telegram listen --fp
```

Generar mensajes en formato JSON

```sh
x telegram listen --json
```

## Uso

```sh
x telegram listen [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--fp` | Guardar los mensajes recibidos en el archivo de datos |
| `--json` | Generar mensajes en formato JSON |
| `--timeout` | Tiempo de espera en segundos |
| `--offset` | Offset inicial |
