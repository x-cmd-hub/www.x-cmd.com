---
url: /pl/mod/env/use.md
---
# x env use

Dodaj wskazany pakiet do środowiska użytkownika. Oparte na `x pkg use`.

## Przykłady

Skonfiguruj używanie node w środowisku użytkownika

```sh
x env use node
```

Skonfiguruj środowisko użytkownika na używanie wersji 1.17.13 go, wersji pypy3.9-v7.3.9 python i wersji v18.12.0 node

```sh
x env use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

Zaktualizuj wszystkie pakiety używane w środowisku użytkownika do wersji domyślnej

```sh
x env use --upgrade --all
```

Zaktualizuj pakiety jq, yq i fzf używane w środowisku użytkownika do wersji domyślnej

```sh
x env use --upgrade jq yq fzf
```

## Użycie

```sh
x env use [OPTIONS] [SUB_COMMAND] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | pakiet i jego wersja, format: &lt;nazwa pakietu&gt;[=&lt;wersja&gt;] |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x env use --upgrade](#x-env-use-upgrade) | aktualizuje wersję wskazanego pakietu używanego w środowisku globalnym, domyślnie do wersji 'default' |


### x env use --upgrade

aktualizuje wersję wskazanego pakietu używanego w środowisku globalnym, domyślnie do wersji 'default'


- **Przykłady**:

Zaktualizuj wszystkie pakiety używane w środowisku użytkownika do wersji domyślnej

```sh
x env use --upgrade --all
```

Zaktualizuj pakiety jq, yq i fzf używane w środowisku użytkownika do wersji domyślnej

```sh
x env use --upgrade jq yq fzf
```

- **Użycie**:

```sh
x env use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | Pakiet i jego wersja, format: &lt;nazwa_pakietu&gt;[=&lt;wersja_do_aktualizacji&gt;] |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x env use --upgrade --all](#x-env-use-upgrade-all) | Aktualizuje wersje wszystkich pakietów w środowisku globalnym |


### x env use --upgrade --all

Aktualizuje wersje wszystkich pakietów w środowisku globalnym


- **Użycie**:

```sh
x env use --upgrade --all
```