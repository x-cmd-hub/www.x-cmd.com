---
url: /es/mod/qywx/react.md
---
# x qywx react

Escuchar mensajes de WXwork y responder automáticamente según el modo especificado

## Ejemplos

Iniciar en el modo predeterminado (echo), devolviendo el mensaje original

```sh
x qywx react
```

Iniciar el modo REPL interactivo, ejecutando los mensajes como comandos y devolviendo la salida

```sh
x qywx react --runner repl
```

Iniciar un servicio de eco simple para comprobar si la comunicación funciona

```sh
x qywx react --runner echo
```

## Uso

```sh
x qywx react [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tiempo de espera del reactor de mensajes |
| `--runner` &lt;name&gt; |  | El modo de ejecución del reactor |
