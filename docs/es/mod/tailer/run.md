---
url: /es/mod/tailer/run.md
---
# x tailer run

Iniciar el escucha de la cola de mensajes, leer y procesar mensajes continuamente

## Uso

```sh
x tailer run [OPTIONS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de la carpeta de la cola de mensajes |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--gc` |  | Umbral de recolección de basura, rotar el archivo de cola tras procesar este número de mensajes |
