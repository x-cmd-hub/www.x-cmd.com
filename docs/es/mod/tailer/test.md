---
url: /es/mod/tailer/test.md
---
# x tailer test

Probar el rendimiento de rendimiento y latencia de tailer

## Ejemplos

Ejemplo: prueba predeterminada con 10000 mensajes

```sh
x tailer test
```

Ejemplo: probar 50000 mensajes

```sh
x tailer test --count 50000
```

Ejemplo: establecer el umbral de GC en 20000 mensajes

```sh
x tailer test --gc 20000
```

Ejemplo: establecer el tamaño de escritura por lotes en 500 mensajes

```sh
x tailer test --batch-size 500
```

Ejemplo: usar /tmp/tailer_test como directorio de prueba

```sh
x tailer test --dir /tmp/tailer_test
```

Ejemplo: ejecutar el remitente en un contenedor Docker

```sh
x tailer test --docker
```

Ejemplo: probar con la imagen bash:3

```sh
x tailer test --docker --docker-image bash:3
```

Ejemplo: probar con la imagen bash:3 y el shell bash

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## Uso

```sh
x tailer test [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--count` |  | Número de mensajes para enviar, por defecto 10000 |
| `--dir` |  | Ruta del directorio de prueba, por defecto ./.tmp |
| `--batch-size` |  | Tamaño del lote al escribir en el archivo de latencia, por defecto 1000 |
| `--gc` |  | Umbral de GC de la cola, rotar el archivo de cola tras procesar este número de mensajes, por defecto 10000 |
| `--docker-image` |  | Nombre de la imagen Docker, por defecto ubuntu |
| `--docker-shell` |  | Shell para usar en el contenedor Docker, por defecto bash |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--docker` | Ejecutar el remitente en un contenedor Docker |
