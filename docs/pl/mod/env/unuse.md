---
url: /pl/mod/env/unuse.md
---
# x env unuse

Usuń wskazany pakiet ze środowiska użytkownika. Oparte na `x pkg unuse`.

## Przykłady

Anuluj pakiety bun i go używane przez `use`

```sh
x env unuse bun go
```

## Użycie

```sh
x env unuse [OPTIONS] <#n>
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
