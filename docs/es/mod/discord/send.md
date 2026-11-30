---
url: /es/mod/discord/send.md
---
# x discord send

Enviar mensajes

## Ejemplos

Enviar mensajes de texto a tu discord

```sh
x discord send <content>
```

Subir un archivo local a tu discord

```sh
x discord send file <file_path>
```

## Uso

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--text` |  | Enviar mensajes de texto |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--file` | Enviar un archivo local |
| `--card` | Enviar mensajes de tipo tarjeta |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | Enviar JSON en bruto |


### x discord send --raw

Enviar JSON en bruto


- **Ejemplos**:

Enviar mensajes markdown al grupo de Discord

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

Leer datos JSON de un archivo y enviar un mensaje

```sh
cat markdown.json | x discord send --raw -
```

- **Uso**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El contenido original del mensaje JSON enviado. Puedes leer datos JSON desde la entrada estándar usando "-" |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--json`, `-j` | Salida en formato JSON |
| `--webhook` | El webhook que utiliza el grupo de bots especificado para enviar mensajes |
