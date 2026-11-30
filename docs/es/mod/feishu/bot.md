---
url: /es/mod/feishu/bot.md
---
# x feishu bot

Enviar mensajes con el bot de grupo de Feishu (webhook)

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x feishu bot send](#x-feishu-bot-send) | Enviar mensajes con el bot de grupo de Feishu (webhook) |


### x feishu bot send

Enviar mensajes con el bot de grupo de Feishu (webhook)


- **Ejemplos**:

Enviar mensajes de texto a Feishu mediante Webhook

```sh
x feishu bot send --text "x-cmd 新版本发布成功"
```

Se enviará un mensaje con el título "Demo of Feishu" que enlaza a "https://x-cmd.com/mod/feishu"

```sh
x feishu bot send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x feishu bot send --raw](#x-feishu-bot-send-raw) | Enviar datos JSON en bruto |
| [x feishu bot send --text](#x-feishu-bot-send-text) | Enviar mensajes de texto |
| [x feishu bot send --richtext](#x-feishu-bot-send-richtext) | Enviar un mensaje de texto enriquecido compuesto de texto, imágenes e hipervínculos |
| [x feishu bot send --image](#x-feishu-bot-send-image) | Enviar mensajes de imagen |
| [x feishu bot send --share_chat](#x-feishu-bot-send-share-chat) | Compartir tarjetas de grupo |


### x feishu bot send --raw

Enviar datos JSON en bruto


- **Ejemplos**:

Enviar mensajes de texto al grupo de Feishu

```sh
x feishu send --raw - <<A
  {
      "msgtype": "text",
      "text": {
          "content": "<content>"
      }
  }
  A
```

Leer datos JSON de un archivo y enviar un mensaje

```sh
cat markdown.json | x feishu send --raw -
```

- **Uso**:

```sh
x feishu bot send --raw <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El contenido original del mensaje JSON enviado. Puede leer datos JSON desde la entrada estándar usando "-" |


### x feishu bot send --text

Enviar mensajes de texto


- **Ejemplos**:

Enviar mensajes de texto al grupo de Feishu

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

- **Uso**:

```sh
x feishu bot send --text <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El contenido del mensaje |


### x feishu bot send --richtext

Enviar un mensaje de texto enriquecido compuesto de texto, imágenes e hipervínculos


- **Ejemplos**:

Se enviará un mensaje con el título "Demo of Feishu" que enlaza a "https://x-cmd.com/mod/feishu"

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Uso**:

```sh
x feishu bot send --richtext
```

### x feishu bot send --image

Enviar mensajes de imagen


- **Ejemplos**:

Enviar una imagen local a tu Feishu

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **Uso**:

```sh
x feishu bot send --image
```

### x feishu bot send --share_chat

Compartir tarjetas de grupo



::: tip
Instrucciones para obtener el ID de chat: https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **Ejemplos**:

Enviar una tarjeta de grupo a tu Feishu

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **Uso**:

```sh
x feishu bot send --share_chat
```