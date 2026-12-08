---
url: /pl/mod/buse/cfg.md
---
# x buse cfg

Zarządzaj plikami konfiguracji i preferencjami modułu buse

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | Wyczyść wszystkie domyślne wartości sesji i przywróć domyślne wartości z pliku konfiguracji |
| [x buse cfg cat](#x-buse-cfg-cat) | Pokaż wszystkie bieżące wartości domyślne sesji |
| [x buse cfg set](#x-buse-cfg-set) | Ustaw wartości domyślne dla bieżącej sesji buse używanej przez moduł |


### x buse cfg clear

Wyczyść wszystkie domyślne wartości sesji i przywróć domyślne wartości z pliku konfiguracji


- **Użycie**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

Pokaż wszystkie bieżące wartości domyślne sesji


- **Użycie**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

Ustaw wartości domyślne dla bieżącej sesji buse używanej przez moduł


- **Użycie**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | Model, który ma być użyty |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | Włącz lub wyłącz tryb headless przeglądarki |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | Włącz lub wyłącz tryb serwera MCP |


### x buse cfg set model=

Model, który ma być użyty


- **Użycie**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

Włącz lub wyłącz tryb headless przeglądarki


- **Użycie**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

Włącz lub wyłącz tryb serwera MCP


- **Użycie**:

```sh
x buse cfg|--cfg set mcp=
```