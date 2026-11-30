---
url: /es/mod/feishu/parse.md
---
# x feishu parse

Analizar los mensajes de Feishu y descargar automáticamente los archivos multimedia

## Ejemplos

Analizar los registros de mensajes de la línea 1 a la 10 del chat oc_xxxxx

```sh
x feishu bot parse oc_xxxxx 1:10
```

Analizar los registros de mensajes a partir de la línea 5 del chat oc_xxxxx

```sh
x feishu bot parse oc_xxxxx 5
```

## Uso

```sh
x feishu parse <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de chat de Feishu o ID de conversación |
| `#2` | Rango de líneas de los mensajes, con formato start:end o start |
