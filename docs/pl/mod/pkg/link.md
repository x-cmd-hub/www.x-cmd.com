---
url: /pl/mod/pkg/link.md
---
# x pkg link

Globalnie włącza pakiet pkg, tworząc dowiązania symboliczne do jego plików wykonywalnych shim we wspólnym katalogu bin pakietu pkg, który jest już w globalnej zmiennej PATH

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pkg link add](#x-pkg-link-add) | Zarejestruj określony pakiet pkg w środowisku globalnym |
| [x pkg link rm](#x-pkg-link-rm) | Wyrejestruj określony pakiet pkg ze środowiska globalnego |
| [x pkg link exist](#x-pkg-link-exist) | Sprawdź, czy określony pakiet pkg jest zarejestrowany w środowisku globalnym |
| [x pkg link ls](#x-pkg-link-ls) | Wypisz pakiety pkg zarejestrowane w środowisku globalnym |


### x pkg link add

Zarejestruj określony pakiet pkg w środowisku globalnym


- **Użycie**:

```sh
x pkg link add [OPTIONS] <#1> <#2>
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


### x pkg link rm

Wyrejestruj określony pakiet pkg ze środowiska globalnego


- **Użycie**:

```sh
x pkg link rm [OPTIONS] <#1> <#2>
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


### x pkg link exist

Sprawdź, czy określony pakiet pkg jest zarejestrowany w środowisku globalnym


- **Użycie**:

```sh
x pkg link exist [OPTIONS] <#1> <#2>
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


### x pkg link ls

Wypisz pakiety pkg zarejestrowane w środowisku globalnym


- **Użycie**:

```sh
x pkg link ls [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--sphere` |  | Identyfikator sphere, domyślnie X |
| `--sphereroot` |  | Ścieżka główna sphere, domyślnie $___X_CMD_PKG_ROOT_SPHERE |
| `--osarch` |  | System i architektura CPU, do których pasuje pakiet, w formacie &lt;os&gt;/&lt;arch&gt;, np. linux/x64. Jeśli nie określono, użyty zostanie system i architektura CPU bieżącego środowiska. |
