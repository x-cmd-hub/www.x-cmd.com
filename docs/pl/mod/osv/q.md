---
url: /pl/mod/osv/q.md
---
# x osv q

Zapytanie o podatnościach wskazanego pakietu i wersji

## Przykłady

Zapytanie o podatnościach wskazanej wersji oprogramowania

```sh
x osv q -p jq -v 1.7.1
```

Zapytanie o podatnościach wskazanego oprogramowania

```sh
x osv q -p OSS-Fuzz,jq
```

Zapytanie o podatnościach powiązanych z określonym commitem

```sh
x osv q -c 6879efc2c1596d11a6a6ad296f80063b558d5e0f
```

## Użycie

```sh
x osv q|query [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-p`, `--pkg` |  | Wskazanie pakietu |
| `-c`, `--commit` |  | Wskazanie commita |
| `-v`, `-version` |  | Wskazanie wersji |
