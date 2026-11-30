---
url: /es/mod/telegram/parse.md
---
# x telegram parse

Analizar mensajes de Telegram y descargar automáticamente los archivos multimedia

## Ejemplos

Analizar los registros de mensajes de la línea 1 a la 10 del chat -967810017

```sh
x telegram parse -967810017 1:10
```

Analizar los registros de mensajes a partir de la línea 5 del chat -967810017

```sh
x telegram parse -967810017 5
```

## Uso

```sh
x telegram parse <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del chat de Telegram o ID del canal |
| `#2` | Rango de líneas de mensajes, con el formato start:end o start |
