---
url: /pl/mod/install/--printcmd.md
---
# x install --printcmd

Wypisz tylko polecenia instalacji oprogramowania (bez wykonywania)

## Przykłady

Wypisz polecenia instalacji bun

```sh
x install --printcmd bun
```

Wyprowadź polecenia instalacji bun w formacie JSON

```sh
x install --printcmd --json bun
```

## Użycie

```sh
x install --printcmd|--dry-run [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa oprogramowania do wyszukania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyjście w formacie JSON (dla agentów AI) |
| `--yml` | Wyjście w formacie YAML |
