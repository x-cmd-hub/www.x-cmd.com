---
url: /es/mod/qywx/listen.md
---
# x qywx listen

Escuchar mensajes de WXwork mediante una conexión larga WebSocket

## Ejemplos

Iniciar la escucha (salida a stdout)

```sh
x qywx listen
```

Generar los mensajes en formato JSON

```sh
x qywx listen --json
```

Iniciar la escucha y guardar los mensajes en un archivo

```sh
x qywx listen --fp
```

## Uso

```sh
x qywx listen [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--fp` | Guardar los mensajes recibidos en el archivo de datos |
| `--json` | Generar en formato JSON |
