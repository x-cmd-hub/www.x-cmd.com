---
url: /pl/mod/pkg/try.md
---
# x pkg try

Ustaw określony pakiet do wypróbowania w kontekście bieżącej sesji powłoki

## Przykłady

Użyj domyślnej wersji jq w bieżącej sesji powłoki

```sh
x pkg try jq
```

Użyj domyślnej wersji bun oraz wersji 1.17.13 go w bieżącej sesji powłoki

```sh
x pkg try bun go=1.17.13
```

## Użycie

```sh
x pkg try [OPTIONS] <#n>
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
