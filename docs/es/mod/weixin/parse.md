---
url: /es/mod/weixin/parse.md
---
# x weixin parse

Analizar mensajes de WeChat, descargando y descifrando automáticamente los archivos multimedia

## Ejemplos

Analizar los registros de mensajes de la línea 1 a la 10

```sh
x weixin parse 1:10
```

Analizar los registros de mensajes a partir de la línea 5

```sh
x weixin parse 5
```

## Uso

```sh
x weixin parse <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Rango de líneas de mensajes, con formato start:end o start |
