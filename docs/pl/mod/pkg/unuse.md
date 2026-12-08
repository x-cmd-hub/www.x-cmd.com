---
url: /pl/mod/pkg/unuse.md
---
# x pkg unuse

Usuń środowisko, w którym określony pakiet został połączony przez use link

## Przykłady

Anuluj bun i go z try w bieżącej sesji powłoki

```sh
x pkg unuse bun go
```

## Użycie

```sh
x pkg unuse [OPTIONS] <#n>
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
