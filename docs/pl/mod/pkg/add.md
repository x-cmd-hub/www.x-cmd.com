---
url: /pl/mod/pkg/add.md
---
# x pkg add

Zainstaluj i wdroż określony pakiet

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pkg add --prebuild](#x-pkg-add-prebuild) | Pobierz i zmigruj określony już skompilowany i spakowany pakiet |


### x pkg add --prebuild

Pobierz i zmigruj określony już skompilowany i spakowany pakiet


- **Użycie**:

```sh
x pkg add --prebuild [OPTIONS] <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa pakietu |
| `#2` | wersja pakietu; jeśli nie określono, używana jest wersja domyślna |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |
