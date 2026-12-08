---
url: /pl/mod/feishu/send.md
---
# x feishu send

Wysyłaj wiadomości za pomocą bota grupowego Feishu (webhook) (równoważne `x feishu bot send`)

## Przykłady

Wysyłaj wiadomości typu tekst do grupy Feishu

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

Zostanie wysłana wiadomość o tytule "Demo of Feishu" z linkiem do "https://x-cmd.com/mod/feishu"

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x feishu send --raw](#x-feishu-send-raw) | Wyślij surowe dane JSON |
| [x feishu send --text](#x-feishu-send-text) | Wyślij wiadomość tekstową |
| [x feishu send --richtext](#x-feishu-send-richtext) | Wyślij wiadomość w formacie wzbogaconym składającą się z tekstu, obrazów i hiperłączy |
| [x feishu send --image](#x-feishu-send-image) | Wyślij wiadomość z obrazem |
| [x feishu send --share_chat](#x-feishu-send-share-chat) | Udostępnij wizytówki grupy |


### x feishu send --raw

Wyślij surowe dane JSON


- **Przykłady**:

Wyślij wiadomości tekstowe do grupy Feishu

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

Odczytaj dane JSON z pliku i wyślij wiadomość

```sh
cat markdown.json | x feishu send --raw -
```

- **Użycie**:

```sh
x feishu send --raw <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Oryginalna treść wysłanej wiadomości JSON. Dane JSON można odczytać ze standardowego wejścia za pomocą "-" |


### x feishu send --text

Wyślij wiadomość tekstową


- **Przykłady**:

Wyślij wiadomości tekstowe do grupy Feishu

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

- **Użycie**:

```sh
x feishu send --text <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Treść wiadomości |


### x feishu send --richtext

Wyślij wiadomość w formacie wzbogaconym składającą się z tekstu, obrazów i hiperłączy


- **Przykłady**:

Zostanie wysłana wiadomość o tytule "Demo of Feishu" z linkiem do "https://x-cmd.com/mod/feishu"

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Użycie**:

```sh
x feishu send --richtext
```

### x feishu send --image

Wyślij wiadomość z obrazem


- **Przykłady**:

Wyślij lokalny obraz do swojego Feishu

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **Użycie**:

```sh
x feishu send --image
```

### x feishu send --share_chat

Udostępnij wizytówki grupy



::: tip
Instrukcja uzyskiwania identyfikatora czatu: https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **Przykłady**:

Wyślij wizytówkę grupy do swojego Feishu

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **Użycie**:

```sh
x feishu send --share_chat
```