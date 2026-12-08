---
url: /pl/mod/dingtalk/send.md
---
# x dingtalk send

Wysyłanie wiadomości za pomocą bota grupy Dingtalk (odpowiednik `x dingtalk bot send`)

## Przykłady

Wysyłanie wiadomości tekstowych do grupy Dingtalk

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

Wysyłanie wiadomości typu markdown do grupy Dingtalk

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Zostanie wysłana wiadomość o tytule "Demo of Dingtalk" z linkiem do "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## Użycie

```sh
x dingtalk send [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--raw` |  | wyślij surowy JSON |
| `--text` |  | Wysyłanie wiadomości typu tekst |
| `--markdown` |  | Wysyłanie wiadomości typu markdown |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--link` | Wysyłanie wiadomości typu link |
| `--richtext` | Wysyłanie wiadomości z tekstem sformatowanym |
| `--sing_action` | Wyślij wiadomość ActionCard z przeskokiem ogólnym |
| `--multi_action` | Wyślij wiadomość ActionCard z niezależnym przeskokiem |
