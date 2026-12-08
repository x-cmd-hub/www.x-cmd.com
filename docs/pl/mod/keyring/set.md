---
url: /pl/mod/keyring/set.md
---
# x keyring set

Zapisz hasło do pęku kluczy; przestrzeń nazw domyślnie to x-cmd-&lt;UID&gt;. Przekaż hasło przez stdin (lub przez cichy monit w tty)


::: tip
Kolejność argumentów pozycyjnych: najpierw service, potem opcjonalne hasło. Przestrzeń nazw nie jest już pozycyjna — przekazuje się ją przez `--ns`.
:::


## Przykłady

Cichy monit hasła w tty

```sh
x keyring set github alice
```

Przekazywanie przez stdin w skrypcie (wolniej printf, nie echo)

```sh
printf '%s' "$pw" | x keyring set github alice
```

Nadpisać domyślną przestrzeń nazw, aby deploy-bot miał własny slot

```sh
x keyring set --ns deploy-bot github alice
```

## Użycie

```sh
x keyring set [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa service |
| `#2` | password (pomiń, aby czytać ze stdin / z monitu tty) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ns`, `--namespace` | nazwa przestrzeni nazw (domyślnie x-cmd-&lt;UID&gt;) |
