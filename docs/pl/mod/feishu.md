---
url: /pl/mod/feishu.md
---
# x feishu

Wysyłaj wiadomości Feishu za pomocą x feishu.


::: tip Bot webhook (x feishu bot)
Zastosowanie: powiadomienia jednostronne do grup, np. powiadomienia o kompilacjach CI/CD (GitHub Actions), alerty monitoringu serwerów

Konfiguracja: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip Inteligentny bot (x feishu abot)
Zastosowanie: wysyłanie i odbieranie wiadomości za pośrednictwem usługi nasłuchu w tle, np. integracja z x claw jako prywatnym asystentem AI

Pierwsza konfiguracja wymaga app_id i app_secret (z utworzenia aplikacji na platformie otwartej Feishu)

Polecenie konfiguracji: x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

Przewodnik konfiguracji: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip Istnieją dwa tryby nasłuchiwania:
1. --admin — Tryb czatu prywatnego (domyślnie),

   nasłuchuje prywatnych rozmów między twórcą bota a botem

   Pierwsze uruchomienie wymaga skonfigurowania owner chat_id

   Polecenie konfiguracji: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Tryb czatu grupowego

   Bez chat_id: automatycznie pobiera listę wszystkich grup i nasłuchuje każdej z nich

   Z chat_id: nasłuchuje wskazanej grupy
:::

::: tip
Jak uzyskać chat_id: strona -&gt; Ustawienia w prawym górnym rogu -&gt; Na dole, aby znaleźć
:::

::: tip Zintegruj inteligentnego bota Feishu z claw jako prywatnym asystentem AI:
1. Skonfiguruj app_id, app_secret i owner chat_id
2. Uruchom usługę nasłuchu Feishu w tle: x feishu abot service start
3. Uruchom x claw, aby połączyć go z Feishu: x claw start --feishu
:::


## Przykłady

Zainicjuj konfigurację w trybie interaktywnym

```sh
x feishu init
```

Wysyłaj wiadomości typu tekst do grupy Feishu

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

Wysyłaj wiadomości tekstowe za pomocą inteligentnego bota

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Uruchom usługę nasłuchu inteligentnego bota (tryb czatu prywatnego)

```sh
x feishu abot service start
```

Uruchom w trybie czatu grupowego i nasłuchuj wszystkich grup

```sh
x feishu abot service start --group
```

Uruchom w trybie czatu grupowego i nasłuchuj wiadomości wskazanej grupy

```sh
x feishu abot service start --group <chat_id>
```

Zatrzymaj usługę nasłuchu (tryb czatu prywatnego)

```sh
x feishu abot service stop
```

Zatrzymaj usługę nasłuchu w trybie czatu grupowego

```sh
x feishu abot service stop --group
```

Uruchom ponownie usługę nasłuchu (tryb czatu prywatnego)

```sh
x feishu abot service restart
```

Sprawdź stan usługi nasłuchu (tryb prywatnego czatu)

```sh
x feishu abot service status
```

Pokaż dzienniki usługi dla wskazanego czatu

```sh
x feishu abot service log <chat_id>
```

Uruchom interaktywny tryb REPL, wykonuj wiadomości jako polecenia i zwracaj wynik

```sh
x feishu react --runner repl
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x feishu send](/pl/mod/feishu/send.md) | Wysyłaj wiadomości za pomocą bota grupowego Feishu (webhook) (równoważne `x feishu bot send`) |
| [x feishu bot](/pl/mod/feishu/bot.md) | Wysyłaj wiadomości za pomocą bota grupowego Feishu (webhook) |
| [x feishu abot](/pl/mod/feishu/abot.md) | Wysyłaj wiadomości i zarządzaj usługą nasłuchu za pomocą inteligentnego bota Feishu |
| [x feishu listen](/pl/mod/feishu/listen.md) | Nasłuch wiadomości Feishu metodą długiego odpytywania |
| [x feishu group](/pl/mod/feishu/group.md) | Wypisz grupy Feishu, pobierz informacje o grupie i jej członkach |
| [x feishu parse](/pl/mod/feishu/parse.md) | Przetwarzaj wiadomości Feishu z automatycznym pobieraniem plików multimedialnych |
| [x feishu react](/pl/mod/feishu/react.md) | Nasłuchuj wiadomości Feishu i automatycznie odpowiadaj w wybranym trybie |
| [x feishu init](/pl/mod/feishu/init.md) | Zainicjuj konfigurację przy użyciu trybu interaktywnego |
| [x feishu login](/pl/mod/feishu/login.md) | Zaloguj się, aby utworzyć bota Feishu przez skanowanie kodu QR |
| [x feishu --cur](/pl/mod/feishu/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x feishu --cfg](/pl/mod/feishu/--cfg.md) | Zarządzanie konfiguracją Feishu |
