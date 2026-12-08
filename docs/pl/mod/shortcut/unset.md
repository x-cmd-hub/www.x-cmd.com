---
url: /pl/mod/shortcut/unset.md
---
# x shortcut unset

Usuń skrót

## Przykłady

Usuń skrót o nazwie mac

```sh
x shortcut unset mac
```

Usuń skrót m w systemie darwin

```sh
x shortcut unset --platform darwin m
```

Usuń wszystkie skróty, których pole x-cmd jest równe mac

```sh
x shortcut unset --by x-cmd mac
```

Usuń wszystkie skróty wskazujące na `ls -lah`

```sh
x shortcut unset --by cmd 'ls -lah'
```

Usuń wszystkie skróty w kategorii openai

```sh
x shortcut unset --by category openai
```

## Użycie

```sh
x shortcut unset [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--platform` |  | Usuń tylko konfigurację skrótów dla wskazanej platformy |
| `--by` |  | Wyszukaj i usuń według wskazanego pola |
