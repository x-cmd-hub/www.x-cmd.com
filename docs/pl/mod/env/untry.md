---
url: /pl/mod/env/untry.md
---
# x env untry

Usuń wskazany pakiet z bieżącej sesji powłoki. Oparte na `x pkg untry`.

## Przykłady

Anuluj bun i go z `try` w bieżącej sesji powłoki

```sh
x env untry bun go
```

## Użycie

```sh
x env untry [OPTIONS] <#n>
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
