---
url: /pl/mod/pkg/path.md
---
# x pkg path

Włącza pakiet pkg, dodając jego katalog bin do PATH bieżącego środowiska, działa tylko w bieżącej sesji powłoki

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pkg path --activate](#x-pkg-path-activate) | Zarejestruj określony pakiet pkg w bieżącym środowisku |
| [x pkg path --deactivate](#x-pkg-path-deactivate) | Wyrejestruj określony pakiet pkg ze środowiska bieżącego |
| [x pkg path add](#x-pkg-path-add) | Zarejestruj określony pakiet pkg w bieżącym środowisku |
| [x pkg path rm](#x-pkg-path-rm) | Wyrejestruj określony pakiet pkg ze środowiska bieżącego |


### x pkg path --activate

Zarejestruj określony pakiet pkg w bieżącym środowisku


- **Użycie**:

```sh
x pkg path --activate [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |


### x pkg path --deactivate

Wyrejestruj określony pakiet pkg ze środowiska bieżącego


- **Użycie**:

```sh
x pkg path --deactivate [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |


### x pkg path add

Zarejestruj określony pakiet pkg w bieżącym środowisku


- **Użycie**:

```sh
x pkg path add [OPTIONS] <#1> <#2>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa pakietu |
| `#2` | wersja pakietu; jeśli nie określono, używana jest wersja domyślna |


- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sociality` |  | Ustaw sociality określonego pakietu pkg, [app&#124;intrusive&#124;adaptive&#124;dev] |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |


### x pkg path rm

Wyrejestruj określony pakiet pkg ze środowiska bieżącego


- **Użycie**:

```sh
x pkg path rm [OPTIONS] <#1> <#2>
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
