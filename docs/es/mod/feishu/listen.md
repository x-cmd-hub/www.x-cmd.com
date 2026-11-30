---
url: /es/mod/feishu/listen.md
---
# x feishu listen

Escucha de sondeo largo para mensajes de Feishu


::: tip Hay dos modos de escucha:
1. --admin — Modo de chat privado (predeterminado), escucha los chats privados entre el creador del bot y el bot
2. --group — Modo de chat de grupo, obtiene automáticamente toda la lista de grupos y escucha cada grupo si no se indica chat_id
:::

::: tip Hay dos modos de salida:
1. --fp — Guardar los mensajes recibidos en el archivo de datos (ruta predeterminada ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv)
2. --json — Enviar los mensajes en formato JSON a la salida estándar
:::


## Ejemplos

Iniciar el servicio de escucha por long polling para mensajes de Feishu (modo chat privado)

```sh
x feishu listen
```

Escuchar en modo chat privado

```sh
x feishu listen --admin
```

Escuchar en modo chat de grupo todos los mensajes de grupo

```sh
x feishu listen --group
```

Escuchar en modo chat de grupo los mensajes del grupo especificado

```sh
x feishu listen --group <chat_id>
```

Iniciar el servicio de escucha y guardar los mensajes en el archivo de datos

```sh
x feishu listen --fp
```

Mostrar los mensajes en formato JSON

```sh
x feishu listen --json
```

## Uso

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--group` |  | Escuchar en modo chat de grupo; si no se indica chat_id, se obtiene automáticamente toda la lista de grupos |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--admin` | Escuchar en modo chat privado |
| `--fp` | Guardar los mensajes recibidos en el archivo de datos |
| `--json` | Mostrar los mensajes en formato JSON |
