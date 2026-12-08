---
url: /pl/mod/eget/upgrade.md
---
# x eget upgrade

Zaktualizuj pliki binarne zainstalowane przez use do najnowszego wydania (pamięć podręczna snap oznacza, że powtarzane 'use' nie aktualizuje automatycznie)


::: tip `x eget use <name>` NIE sprawdza automatycznie aktualizacji — po pierwszej instalacji kolejne wywołania zawsze trafiają w pamięć podręczną snap, bez ruchu sieciowego.
Aby otrzymać najnowsze wydanie, musisz jawnie uruchomić `x eget upgrade`.

Zwykłe `x eget upgrade` (bez argumentów, bez --all) kończy się błędem, aby uniknąć pomyłek — podaj nazwę albo --all.

`update` to alias `upgrade` (eget nie ma indeksu pakietów, więc oba są synonimami).
:::


## Przykłady

Podgląd wszystkich plików do aktualizacji (bez zmian w systemie plików)

```sh
x eget upgrade --dry-run --all
```

Zaktualizuj wszystkie pliki binarne śledzone przez use

```sh
x eget upgrade --all
```

Zaktualizuj tylko wpisy pasujące według binname lub owner/repo

```sh
x eget upgrade fzf
```

## Użycie

```sh
x eget upgrade [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa lub owner/repo (dokładne dopasowanie po binname, w przeciwnym razie dopasowanie fragmentu po owner/repo) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--all` | Zaktualizuj wszystkie pliki binarne śledzone przez use |
| `--dry-run` | Wyświetla tylko porównanie bieżąca→najnowsza; nie pobiera ani nie zastępuje plików |
