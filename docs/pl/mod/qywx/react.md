---
url: /pl/mod/qywx/react.md
---
# x qywx react

Nasłuchuj wiadomości WXwork i automatycznie odpowiadaj zgodnie z określonym trybem

## Przykłady

Uruchom w trybie domyślnym (echo), zwracając oryginalną wiadomość

```sh
x qywx react
```

Uruchom tryb REPL, wykonując wiadomości jako polecenia i zwracając wynik

```sh
x qywx react --runner repl
```

Uruchom prostą usługę echa, aby sprawdzić działanie komunikacji

```sh
x qywx react --runner echo
```

## Użycie

```sh
x qywx react [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Limit czasu dla reaktora wiadomości |
| `--runner` &lt;name&gt; |  | Tryb wykonania reaktora |
