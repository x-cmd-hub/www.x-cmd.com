---
url: /pl/mod/dingtalk.md
---
# x dingtalk

Użyj x dingtalk do wysyłania wiadomości do grupy Dingtalk. Przy pierwszym użyciu należy skonfigurować adres URL webhooka.


::: tip Instrukcja uzyskania adresu URL webhooka dla bota grupy Dingtalk: https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- W środowisku interaktywnym można użyć `x dingtalk init` w celu zainicjowania konfiguracji. Konfiguracja zostanie zapisana lokalnie.
- Można także wykonać polecenie `x dingtalk --cfg webhook=<webhook_url>`, aby dodać adres URL webhooka.
:::


## Przykłady

ustaw adres URL webhooka

```sh
x dingtalk --cfg webhook=<webhook>
```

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
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--cfg` |  | Zarządzanie konfiguracją Dingtalk |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | Zarządzanie wartościami domyślnymi bieżącej sesji |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x dingtalk send](/pl/mod/dingtalk/send.md) | Wysyłanie wiadomości za pomocą bota grupy Dingtalk (odpowiednik `x dingtalk bot send`) |
| [x dingtalk bot](/pl/mod/dingtalk/bot.md) | Wysyłanie wiadomości za pomocą bota grupy Dingtalk |
| [x dingtalk init](/pl/mod/dingtalk/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
