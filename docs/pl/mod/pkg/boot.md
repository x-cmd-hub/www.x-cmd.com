---
url: /pl/mod/pkg/boot.md
---
# x pkg boot

Skonfiguruj wymagane zmienne środowiskowe pakietu, na przykład JAVA_HOME dla java

## Przykłady

Skonfiguruj wymagane zmienne środowiskowe dla node

```sh
x pkg boot node
```

## Użycie

```sh
x pkg boot [OPTIONS] <#1> <#2>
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
