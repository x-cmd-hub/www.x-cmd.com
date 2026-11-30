---
url: /es/mod/feishu/react.md
---
# x feishu react

Escuchar mensajes de Feishu y responder automáticamente según el modo indicado

## Ejemplos

Iniciar en modo predeterminado (eco) y devolver el mensaje original

```sh
x feishu react
```

Iniciar el modo REPL interactivo, ejecutar los mensajes como comandos y devolver la salida

```sh
x feishu react --runner repl
```

Iniciar un servicio de eco sencillo para comprobar si la comunicación funciona

```sh
x feishu react --runner echo
```

## Uso

```sh
x feishu react [OPTIONS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Tiempo de espera del reactor de mensajes |
| `--runner` &lt;name&gt; |  | Modo de ejecución del reactor |
