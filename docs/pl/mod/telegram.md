---
url: /pl/mod/telegram.md
---
# x telegram

Użyj `x telegram`, aby wysyłać wiadomości do swojej grupy lub kanału Telegram. Przy pierwszym użyciu wymaga skonfigurowania tokenu bota.


::: tip Bot grupy (x telegram bot)
Zastosowanie: powiadomienia jednokierunkowe do grup/kanałów, np. powiadomienia o kompilacjach CI/CD, alerty monitoringu serwerów

Pierwsza konfiguracja wymaga tokenu bota

Polecenie konfiguracji: x telegram --cfg token=&lt;token&gt;

Przewodnik konfiguracji: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip Zintegruj x claw jako prywatnego asystenta AI:
1. Skonfiguruj token bota
2. Uruchom usługę bramy Telegram: x telegram bot service start
3. Uruchom x claw z Telegram: x claw start --telegram
:::


## Przykłady

Zainicjuj konfigurację w trybie interaktywnym

```sh
x telegram init
```

Ustaw token bota grupy

```sh
x telegram --cfg token=<token>
```

Wyślij wiadomości tekstowe do grupy Telegram

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Wyślij wiadomości tekstowe do kanału Telegram

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Wyślij obrazy a.png do grupy Telegram

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

Uruchom usługę bramy Telegram

```sh
x telegram bot service start
```

Pokaż stan usługi bramy

```sh
x telegram bot service status
```

Pokaż dziennik usługi bramy

```sh
x telegram bot service log
```

Zatrzymaj usługę bramy

```sh
x telegram bot service stop
```

## Użycie

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--cfg` |  | Zarządzaj konfiguracją Telegram |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | Zarządzanie wartościami domyślnymi bieżącej sesji |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x telegram send](/pl/mod/telegram/send.md) | Wysyłanie wiadomości za pomocą bota grupowego Telegram (odpowiednik `x telegram bot send`) |
| [x telegram bot](/pl/mod/telegram/bot.md) | Wysyłanie wiadomości za pomocą bota grupowego Telegram |
| [x telegram listen](/pl/mod/telegram/listen.md) | Długie odpytywanie wiadomości Telegram |
| [x telegram parse](/pl/mod/telegram/parse.md) | Przetwarzaj wiadomości Telegram i automatycznie pobieraj pliki multimedialne |
| [x telegram init](/pl/mod/telegram/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
| [x telegram react](/pl/mod/telegram/react.md) | Nasłuchuj wiadomościom Telegram i automatycznie odpowiadaj w wybranym trybie |
