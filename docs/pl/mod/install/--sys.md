---
url: /pl/mod/install/--sys.md
---
# x install --sys

Instaluj za pomocą systemowego menedżera pakietów (brew, apt, dnf, apk itd.)

## Przykłady

Zainstaluj bun za pomocą systemowego menedżera pakietów

```sh
x install --sys bun
```

Wypisz polecenie instalacji bun przez systemowego menedżera pakietów

```sh
x install --sys --printcmd bun
```

Bezpośrednio zainstaluj bun systemowym menedżerem pakietów (pomiń zarejestrowane metody)

```sh
x install --sys --direct bun
```

## Użycie

```sh
x install --sys [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa oprogramowania do instalacji |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--direct` | Pomiń zarejestrowane metody i użyj bezpośrednio systemowego menedżera pakietów |
| `--printcmd`, `--dry-run` | Wypisz polecenie instalacji systemowego menedżera pakietów bez wykonywania |
