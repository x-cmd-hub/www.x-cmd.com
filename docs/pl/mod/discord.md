---
url: /pl/mod/discord.md
---
# x discord

Użyj x discord, aby wysyłać wiadomości na swoją grupę Discorda. Przy pierwszym użyciu trzeba skonfigurować adres url webhooka.


::: tip Instrukcja uzyskania adresu url webhooka dla bota grupowego Discorda:  https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- W środowisku interaktywnym użyj `x discord init`, aby zainicjować konfigurację. Konfiguracja zostanie zapisana lokalnie.
- Uruchom polecenie `x discord --cfg webhook=<webhook_url>`, aby dodać adres url webhooka.
:::


## Przykłady

Wyślij wiadomości tekstowe na swoim Discordzie

```sh
x discord send <content>
```

## Użycie

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--cfg` |  | Zarządzanie konfiguracją Discorda |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | Zarządzanie wartościami domyślnymi bieżącej sesji |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x discord send](/pl/mod/discord/send.md) | Wysyłanie wiadomości |
| [x discord bot](/pl/mod/discord/bot.md) | Wysyłanie wiadomości |
| [x discord init](/pl/mod/discord/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
