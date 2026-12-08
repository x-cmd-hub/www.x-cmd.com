---
url: /pl/mod/shortcut/enable.md
---
# x shortcut enable

Włącz skróty

## Przykłady

Włącz skrót o nazwie mac

```sh
x shortcut enable mac
```

Włącz skrót m w systemie darwin

```sh
x shortcut enable --platform darwin m
```

Włącz wszystkie skróty, których pole x-cmd jest równe mac

```sh
x shortcut enable --by x-cmd mac
```

Włącz wszystkie skróty w kategorii openai

```sh
x shortcut enable --by category openai
```

## Użycie

```sh
x shortcut enable [OPTIONS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--platform` |  | Włącz tylko skróty dla wskazanej platformy |
| `--by` |  | Włącz zbiorczo według wskazanego pola |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shortcut enable --set](#x-shortcut-enable-set) | Włącz i ustaw skrót (uruchom set, jeśli nie znaleziono) |


### x shortcut enable --set

Włącz i ustaw skrót (uruchom set, jeśli nie znaleziono)


- **Użycie**:

```sh
x shortcut enable --set
```