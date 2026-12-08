---
url: /pl/mod/pkg/use.md
---
# x pkg use

Ustaw określony pakiet w środowisku globalnym

## Przykłady

Skonfiguruj node do użycia w środowisku globalnym

```sh
x pkg use node
```

Skonfiguruj środowisko globalne do użycia wersji 1.17.13 go, wersji pypy3.9-v7.3.9 python oraz wersji v18.12.0 node

```sh
x pkg use go=1.17.13 python=pypy3.9-v7.3.9 node=v18.12.0
```

## Użycie

```sh
x pkg use [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg use --upgrade](#x-pkg-use-upgrade) | aktualizuje wersję wskazanego pakietu używanego w środowisku globalnym, domyślnie do wersji 'default' |


### x pkg use --upgrade

aktualizuje wersję wskazanego pakietu używanego w środowisku globalnym, domyślnie do wersji 'default'


- **Przykłady**:

Zaktualizuj wszystkie pakiety używane w środowisku globalnym do wersji domyślnej

```sh
x pkg use --upgrade --all
```

Zaktualizuj pakiety jq, yq i fzf używane w środowisku globalnym do wersji domyślnej

```sh
x pkg use --upgrade jq yq fzf
```

- **Użycie**:

```sh
x pkg use --upgrade [OPTIONS] [SUB_COMMAND] <#n>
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
| [x pkg use --upgrade --all](#x-pkg-use-upgrade-all) | Aktualizuje wersje wszystkich pakietów w środowisku globalnym |


### x pkg use --upgrade --all

Aktualizuje wersje wszystkich pakietów w środowisku globalnym


- **Użycie**:

```sh
x pkg use --upgrade --all
```