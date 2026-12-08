---
url: /pl/mod/weixin.md
---
# x weixin

Użyj x weixin, aby wysyłać wiadomości do clawbota WeChat. Przy pierwszym użyciu wymagana jest konfiguracja logowania kodem QR.


::: tip
- W środowisku interaktywnym użyj `x weixin login`, aby zalogować się kodem QR. Dane logowania zostaną zapisane lokalnie.
- Uruchom `x weixin --cfg bot_token=<bot_token>`, aby bezpośrednio ustawić token bota.
:::


## Przykłady

Logowanie do bota WeChat kodem QR

```sh
x weixin login
```

Rozpocznij nasłuch wiadomości

```sh
x weixin listen poll
```

Wyślij wiadomość tekstową do bota WeChat

```sh
x weixin send --text "Hello from WeChat bot"
```

Wyślij obraz do bota WeChat

```sh
x weixin send --image /path/to/image.jpg
```

Wyślij plik do bota WeChat

```sh
x weixin send --file /path/to/file.pdf
```

Uruchom interaktywny tryb REPL: wiadomości są wykonywane jako polecenia, a wynik jest zwracany

```sh
x weixin react --runner repl
```

Przetwórz 10 ostatnich wpisów wiadomości (w tym pobieranie i deszyfrowanie mediów)

```sh
x weixin parse 1:10
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x weixin bot](/pl/mod/weixin/bot.md) | Funkcje bota WeChat |
| [x weixin send](/pl/mod/weixin/send.md) | Wyślij wiadomości do bota WeChat (skrót dla 'x weixin bot send') |
| [x weixin login](/pl/mod/weixin/login.md) | Logowanie do bota WeChat kodem QR |
| [x weixin listen](/pl/mod/weixin/listen.md) | Długie odpytywanie wiadomości WeChat |
| [x weixin parse](/pl/mod/weixin/parse.md) | Przetwórz wiadomości WeChat, automatycznie pobierając i deszyfrując pliki multimedialne |
| [x weixin react](/pl/mod/weixin/react.md) | Nasłuchuj wiadomości WeChat i automatycznie odpowiadaj zgodnie z wybranym trybem |
| [x weixin --cur](/pl/mod/weixin/--cur.md) | Zarządzanie wartościami domyślnymi bieżącej sesji |
| [x weixin --cfg](/pl/mod/weixin/--cfg.md) | Zarządzanie konfiguracją WeChat |
