---
url: /pl/mod/qywx.md
---
# x qywx

Wysyłanie i odbieranie wiadomości WXwork przy użyciu x qywx.


::: tip Bot webhook (x qywx bot)
Zastosowanie: jednokierunkowe powiadomienia do grup, np. powiadomienia o kompilacji CI/CD (GitHub Actions), alerty monitoringu serwerów

Konfiguracja: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip Inteligentny bot (x qywx abot)
Zastosowanie: wysyłanie i odbieranie wiadomości za pośrednictwem usługi nasłuchu w tle przez WebSocket

Pierwsza konfiguracja wymaga bot_id i bot_secret (z utworzenia aplikacji na otwartej platformie WXwork)

Polecenie konfiguracji: x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip Zintegruj claw jako prywatnego asystenta AI:
1. Skonfiguruj bot_id i bot_secret
2. Uruchom usługę nasłuchu WXwork w tle: x qywx abot service start
3. Uruchom x claw, aby zintegrować go z WXwork: x claw start --qywx
:::


## Przykłady

Zainicjuj konfigurację w trybie interaktywnym

```sh
x qywx init
```

Wysyłanie wiadomości tekstowych do grupy WXwork

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

Wysyłanie wiadomości tekstowych za pomocą inteligentnego bota

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Uruchom usługę nasłuchu inteligentnego bota

```sh
x qywx abot service start
```

Zatrzymaj usługę nasłuchu

```sh
x qywx abot service stop
```

Uruchom tryb REPL, wykonując wiadomości jako polecenia i zwracając wynik

```sh
x qywx react --runner repl
```

## Użycie

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--cfg` |  | zarządzaj konfiguracją Qywx |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--cur` | zarządzanie wartościami domyślnymi bieżącej sesji |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x qywx send](/pl/mod/qywx/send.md) | Wysyłanie wiadomości za pomocą bota grupy WXwork (równoważne z `x qywx bot send`) |
| [x qywx bot](/pl/mod/qywx/bot.md) | Wysyłanie wiadomości za pomocą bota grupy WXwork |
| [x qywx abot](/pl/mod/qywx/abot.md) | Wysyłanie wiadomości i zarządzanie usługą nasłuchu za pomocą inteligentnego bota WXwork |
| [x qywx react](/pl/mod/qywx/react.md) | Nasłuchuj wiadomości WXwork i automatycznie odpowiadaj zgodnie z określonym trybem |
| [x qywx listen](/pl/mod/qywx/listen.md) | Nasłuchuj wiadomości WXwork przez długotrwałe połączenie WebSocket |
| [x qywx init](/pl/mod/qywx/init.md) | Zainicjuj konfigurację w trybie interaktywnym |
