---
url: /pl/mod/weixin/react.md
---
# x weixin react

Nasłuchuj wiadomości WeChat i automatycznie odpowiadaj zgodnie z wybranym trybem

## Przykłady

Uruchom w trybie domyślnym (echo), zwracając oryginalną wiadomość

```sh
x weixin react
```

Uruchom interaktywny tryb REPL: wiadomości są wykonywane jako polecenia, a wynik jest zwracany

```sh
x weixin react --runner repl
```

Uruchom prostą usługę echa, aby sprawdzić działanie komunikacji

```sh
x weixin react --runner echo
```

## Użycie

```sh
x weixin react [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Limit czasu reaktora wiadomości |
| `--runner` &lt;name&gt; |  | Tryb działania reaktora |
