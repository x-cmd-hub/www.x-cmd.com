---
url: /pt-pt/mod/feishu/bot.md
---
# x feishu bot

Enviar mensagens usando o bot de grupo do Feishu (webhook)

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x feishu bot send](#x-feishu-bot-send) | Enviar mensagens usando o bot de grupo do Feishu (webhook) |


### x feishu bot send

Enviar mensagens usando o bot de grupo do Feishu (webhook)


- **Exemplos**:

Enviar mensagens de texto para o Feishu via Webhook

```sh
x feishu bot send --text "x-cmd 新版本发布成功"
```

Será enviada uma mensagem com o título "Demo of Feishu" que contém um link para "https://x-cmd.com/mod/feishu"

```sh
x feishu bot send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu bot send --raw](#x-feishu-bot-send-raw) | Enviar dados JSON em bruto |
| [x feishu bot send --text](#x-feishu-bot-send-text) | Enviar mensagens de texto |
| [x feishu bot send --richtext](#x-feishu-bot-send-richtext) | Enviar uma mensagem de texto rico composta por texto, imagens e hiperlinks |
| [x feishu bot send --image](#x-feishu-bot-send-image) | Enviar mensagens de imagem |
| [x feishu bot send --share_chat](#x-feishu-bot-send-share-chat) | Partilhar cartões de grupo |


### x feishu bot send --raw

Enviar dados JSON em bruto


- **Exemplos**:

Enviar mensagens de texto para o grupo do Feishu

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

Ler dados JSON de um ficheiro e enviar uma mensagem

```sh
cat markdown.json | x feishu send --raw -
```

- **Utilização**:

```sh
x feishu bot send --raw <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O conteúdo original da mensagem JSON enviada. Podes ler dados JSON da entrada padrão usando "-" |


### x feishu bot send --text

Enviar mensagens de texto


- **Exemplos**:

Enviar mensagens de texto para o grupo do Feishu

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

- **Utilização**:

```sh
x feishu bot send --text <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O conteúdo da mensagem |


### x feishu bot send --richtext

Enviar uma mensagem de texto rico composta por texto, imagens e hiperlinks


- **Exemplos**:

Será enviada uma mensagem com o título "Demo of Feishu" com uma ligação para "https://x-cmd.com/mod/feishu"

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Utilização**:

```sh
x feishu bot send --richtext
```

### x feishu bot send --image

Enviar mensagens de imagem


- **Exemplos**:

Enviar uma imagem local para o teu Feishu

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **Utilização**:

```sh
x feishu bot send --image
```

### x feishu bot send --share_chat

Partilhar cartões de grupo



::: tip
Instruções para obter o ID do chat: https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **Exemplos**:

Enviar um cartão de grupo para o teu Feishu

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **Utilização**:

```sh
x feishu bot send --share_chat
```