---
url: /pl/mod/dingtalk/bot.md
---
# x dingtalk bot

Wysyłanie wiadomości za pomocą bota grupy Dingtalk

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | Wysyłanie wiadomości za pomocą bota grupy Dingtalk |


### x dingtalk bot send

Wysyłanie wiadomości za pomocą bota grupy Dingtalk


- **Przykłady**:

Wysyłanie wiadomości tekstowych do grupy Dingtalk

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

Wysyłanie wiadomości typu markdown do grupy Dingtalk

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Zostanie wysłana wiadomość o tytule "Demo of Dingtalk" z linkiem do "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **Użycie**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--raw` |  | wyślij surowy JSON |
| `--text` |  | Wysyłanie wiadomości typu tekst |
| `--markdown` |  | Wysyłanie wiadomości typu markdown |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--link` | Wysyłanie wiadomości typu link |
| `--richtext` | Wysyłanie wiadomości z tekstem sformatowanym |
| `--sing_action` | Wyślij wiadomość ActionCard z przeskokiem ogólnym |
| `--multi_action` | Wyślij wiadomość ActionCard z niezależnym przeskokiem |
