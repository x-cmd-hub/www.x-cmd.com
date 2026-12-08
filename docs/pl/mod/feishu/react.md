---
url: /pl/mod/feishu/react.md
---
# x feishu react

Nasłuchuj wiadomości Feishu i automatycznie odpowiadaj w wybranym trybie

## Przykłady

Uruchom w trybie domyślnym (echo) i zwróć oryginalną wiadomość

```sh
x feishu react
```

Uruchom interaktywny tryb REPL, wykonuj wiadomości jako polecenia i zwracaj wynik

```sh
x feishu react --runner repl
```

Uruchom prostą usługę echa, aby sprawdzić, czy komunikacja działa

```sh
x feishu react --runner echo
```

## Użycie

```sh
x feishu react [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Limit czasu reaktora wiadomości |
| `--runner` &lt;name&gt; |  | Tryb wykonania reaktora |
