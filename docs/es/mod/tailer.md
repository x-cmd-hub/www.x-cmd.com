---
url: /es/mod/tailer.md
---
# x tailer

Marco de cola de mensajes para agentes.



Soporta el modo de varios escritores y un lector para la comunicación

A2A (de agente a agente).


::: tip Usa run para iniciar el escucha y send para enviar mensajes.
Establece la variable de entorno ___X_CMD_TAILER_HANDLE para personalizar el manejador de mensajes.
:::


## Ejemplos

Ejemplo: iniciar el escucha de la cola de mensajes

```sh
x tailer run /tmp/mq
```

Ejemplo: enviar un mensaje a la cola

```sh
x tailer send /tmp/mq "hello world"
```

Ejemplo: establecer el umbral de GC en 20000 mensajes

```sh
x tailer run --gc 20000 /tmp/mq
```

Ejemplo: consultar el número de mensajes pendientes

```sh
x tailer pending /tmp/mq
```

Ejemplo: suscribir la cola mymq al directorio de suscripción

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Ejemplo: suscripción única, se cancela automáticamente tras publicar

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

Ejemplo: dar de baja mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Ejemplo: publicar un mensaje a todos los suscriptores

```sh
x tailer pub /tmp/subscriptions
```

Ejemplo: publicar a los suscriptores únicos

```sh
x tailer pub --once /tmp/subscriptions
```

Ejemplo: probar el rendimiento y la latencia con 10000 mensajes

```sh
x tailer test --count 10000
```

Ejemplo: ejecutar el remitente en un contenedor Docker para la prueba

```sh
x tailer test --docker 10000
```

Ejemplo: probar con la imagen bash:3 y el shell sh

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tailer run](/es/mod/tailer/run.md) | Iniciar el escucha de la cola de mensajes, leer y procesar mensajes continuamente |
| [x tailer send](/es/mod/tailer/send.md) | Enviar un mensaje a la cola |
| [x tailer pending](/es/mod/tailer/pending.md) | Consultar el número de mensajes pendientes en la cola |
| [x tailer stop](/es/mod/tailer/stop.md) | Detener un escucha de la cola de mensajes en ejecución |
| [x tailer sub](/es/mod/tailer/sub.md) | Suscribir una cola de mensajes |
| [x tailer unsub](/es/mod/tailer/unsub.md) | Dar de baja una cola de mensajes |
| [x tailer pub](/es/mod/tailer/pub.md) | Publicar un mensaje a todos los suscriptores |
| [x tailer test](/es/mod/tailer/test.md) | Probar el rendimiento de rendimiento y latencia de tailer |
| [x tailer sublist](/es/mod/tailer/sublist.md) | Listar todos los suscriptores |
| [x tailer service](/es/mod/tailer/service.md) | Gestionar el servicio Gateway |
