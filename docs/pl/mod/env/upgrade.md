---
url: /pl/mod/env/upgrade.md
---
# x env upgrade

Zaktualizuj pakiety w środowisku użytkownika do wersji 'default'. Oparte na `x pkg upgrade`.

## Przykłady

Zaktualizuj wszystkie pakiety używane w środowisku użytkownika do wersji domyślnej

```sh
x env upgrade --all
```

Zaktualizuj pakiety jq, yq i fzf używane w środowisku użytkownika do wersji domyślnej

```sh
x env upgrade jq yq fzf
```

## Użycie

```sh
x env upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x env upgrade --all](#x-env-upgrade-all) | Aktualizuje wersje wszystkich pakietów w środowisku globalnym |


### x env upgrade --all

Aktualizuje wersje wszystkich pakietów w środowisku globalnym


- **Użycie**:

```sh
x env upgrade --all
```