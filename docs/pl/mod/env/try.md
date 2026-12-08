---
url: /pl/mod/env/try.md
---
# x env try

Tymczasowo użyj wskazanego pakietu w bieżącej sesji powłoki. Oparte na `x pkg try`.

## Przykłady

Użyj domyślnej wersji jq w bieżącej sesji powłoki

```sh
x env try jq
```

Użyj domyślnej wersji bun oraz wersji 1.17.13 go w bieżącej sesji powłoki

```sh
x env try bun go=1.17.13
```

## Użycie

```sh
x env try [OPTIONS] <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Aplikacja pkg i jej wersja, format: &lt;nazwa pakietu&gt;=&lt;numer wersji&gt; |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |
