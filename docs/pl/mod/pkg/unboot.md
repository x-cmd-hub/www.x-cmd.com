---
url: /pl/mod/pkg/unboot.md
---
# x pkg unboot

Wyczyść zmienne środowiskowe ustawione przez moduł pkg dla pakietu

## Przykłady

Wyczyść zmienne środowiskowe ustawione przez moduł pkg dla node

```sh
x pkg unboot node
```

## Użycie

```sh
x pkg unboot [OPTIONS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa pakietu |
| `#2` | wersja pakietu; jeśli nie określono, używana jest wersja domyślna |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |
