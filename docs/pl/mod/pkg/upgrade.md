---
url: /pl/mod/pkg/upgrade.md
---
# x pkg upgrade

Zaktualizuj wersję określonego pakietu używanego w środowisku globalnym, domyślnie do wersji 'default'

## Przykłady

Zaktualizuj wszystkie pakiety używane w środowisku globalnym do wersji domyślnej

```sh
x pkg upgrade --all
```

Zaktualizuj pakiety jq, yq i fzf używane w środowisku globalnym do wersji domyślnej

```sh
x pkg upgrade jq yq fzf
```

## Użycie

```sh
x pkg upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Pakiet i jego wersja, format: &lt;nazwa_pakietu&gt;[=&lt;wersja_do_aktualizacji&gt;] |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pkg upgrade --all](#x-pkg-upgrade-all) | Aktualizuje wersje wszystkich pakietów w środowisku globalnym |


### x pkg upgrade --all

Aktualizuje wersje wszystkich pakietów w środowisku globalnym


- **Użycie**:

```sh
x pkg upgrade --all
```