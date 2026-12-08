---
url: /pl/mod/osv/vuln.md
---
# x osv vuln

Pobierz informacje o podatności na podstawie jej identyfikatora

## Przykłady

Pobierz informacje o podatności OSV-2020-111.

```sh
x osv vuln OSV-2020-111
```

Pobierz informacje o podatności OSV-2020-111 i wypisz je w formacie JSON.

```sh
x osv vuln --json OSV-2020-111
```

## Użycie

```sh
x osv vuln [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Identyfikator podatności |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wyjście w formacie YAML |
| `--json` | Wyjście w formacie JSON |
