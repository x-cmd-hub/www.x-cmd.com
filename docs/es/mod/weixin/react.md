---
url: /es/mod/weixin/react.md
---
# x weixin react

Escuchar mensajes de WeChat y responder automáticamente según el modo especificado

## Ejemplos

Iniciar en el modo predeterminado (echo) devolviendo el mensaje original

```sh
x weixin react
```

Iniciar el modo REPL interactivo, ejecutar los mensajes como comandos y devolver la salida

```sh
x weixin react --runner repl
```

Iniciar un servicio de eco simple para comprobar si la comunicación funciona

```sh
x weixin react --runner echo
```

## Uso

```sh
x weixin react [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tiempo de espera del reactor de mensajes |
| `--runner` &lt;name&gt; |  | El modo de ejecución del reactor |
