---
url: /pl/mod/shortcut/disable.md
---
# x shortcut disable

Wyłącz skróty

## Przykłady

Wyłącz skrót o nazwie mac

```sh
x shortcut disable mac
```

Wyłącz skrót m w systemie darwin

```sh
x shortcut disable --platform darwin m
```

Wyłącz wszystkie skróty, których pole word jest równe m

```sh
x shortcut disable --by word m
```

Wyłącz wszystkie skróty, których pole x-cmd jest równe mac

```sh
x shortcut disable --by x-cmd mac
```

Wyłącz wszystkie skróty wskazujące na `ls -lah`

```sh
x shortcut disable --by cmd 'ls -lah'
```

Wyłącz wszystkie skróty w kategorii openai

```sh
x shortcut disable --by category openai
```

## Użycie

```sh
x shortcut disable [OPTIONS] [SUB_COMMAND]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--platform` |  | Wyłącz tylko skróty dla wskazanej platformy |
| `--by` |  | Wyłącz zbiorczo według wskazanego pola |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shortcut disable --set](#x-shortcut-disable-set) | Wyłącz i ustaw skrót (uruchom set, jeśli nie znaleziono) |


### x shortcut disable --set

Wyłącz i ustaw skrót (uruchom set, jeśli nie znaleziono)


- **Użycie**:

```sh
x shortcut disable --set
```