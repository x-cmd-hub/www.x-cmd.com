---
url: /pl/mod/keyring/get.md
---
# x keyring get

Pobierz z pęku kluczy już zapisane hasło

## Przykłady

domyślną przestrzeń nazw jest x-cmd-&lt;UID&gt;; aby odczytać wpis z innej przestrzeni nazw, użyj --ns

```sh
x keyring get --ns alice github
```

## Użycie

```sh
x keyring get [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa service |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ns`, `--namespace` | nazwa przestrzeni nazw (domyślnie x-cmd-&lt;UID&gt;) |
