---
url: /es/mod/telegram/react.md
---
# x telegram react

Escuchar mensajes de Telegram y responder automáticamente según el modo especificado

## Ejemplos

Iniciar en modo predeterminado (echo), devolviendo el mensaje original

```sh
x telegram react
```

Iniciar el modo REPL interactivo, ejecutando los mensajes como comandos y devolviendo la salida

```sh
x telegram react --runner repl
```

Iniciar un servicio de eco simple para comprobar si la comunicación funciona

```sh
x telegram react --runner echo
```

## Uso

```sh
x telegram react [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tiempo de espera del reactor de mensajes |
| `--runner` &lt;name&gt; |  | El modo de ejecución del reactor |
