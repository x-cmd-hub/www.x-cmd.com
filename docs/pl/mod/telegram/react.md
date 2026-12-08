---
url: /pl/mod/telegram/react.md
---
# x telegram react

Nasłuchuj wiadomościom Telegram i automatycznie odpowiadaj w wybranym trybie

## Przykłady

Uruchom w trybie domyślnym (echo), zwracając oryginalną wiadomość

```sh
x telegram react
```

Uruchom interaktywny tryb REPL, wykonując wiadomości jako polecenia i zwracając wynik

```sh
x telegram react --runner repl
```

Uruchom prostą usługę echo, aby sprawdzić działanie komunikacji

```sh
x telegram react --runner echo
```

## Użycie

```sh
x telegram react [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Limit czasu dla reagatora wiadomości |
| `--runner` &lt;name&gt; |  | Tryb wykonania reagatora |
