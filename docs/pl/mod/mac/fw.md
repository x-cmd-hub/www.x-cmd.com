---
url: /pl/mod/mac/fw.md
---
# x mac fw

Zarządzaj zaporą sieciową

## Przykłady

Pokaż informacje o zaporze sieciowej

```sh
x mac fw info
```

Włącz zaporę sieciową

```sh
x mac fw enable
```

Dodaj aplikację Raycast do reguł zapory sieciowej

```sh
x mac fw app add /Applications/Raycast.app
```

Włącz tryb Stealth Mode, aby host nie odpowiadał na ping i niektóre skanowania

```sh
x mac fw stealth enable
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | Pokaż informacje o zaporze sieciowej |
| [x mac fw enable](#x-mac-fw-enable) | Włącz zaporę sieciową |
| [x mac fw disable](#x-mac-fw-disable) | Wyłącz zaporę sieciową |
| [x mac fw blockall](#x-mac-fw-blockall) | Steruj trybem "Block All Connections" zapory sieciowej |
| [x mac fw app](#x-mac-fw-app) | Zarządzaj aplikacjami w regułach zapory sieciowej |
| [x mac fw logging](#x-mac-fw-logging) | Zarządzanie dziennikowaniem zapory sieciowej |
| [x mac fw stealth](#x-mac-fw-stealth) | Zarządzaj trybem Stealth Mode zapory sieciowej |


### x mac fw info

Pokaż informacje o zaporze sieciowej


- **Użycie**:

```sh
x mac fw info
```

### x mac fw enable

Włącz zaporę sieciową


- **Użycie**:

```sh
x mac fw enable
```

### x mac fw disable

Wyłącz zaporę sieciową


- **Użycie**:

```sh
x mac fw disable
```

### x mac fw blockall

Steruj trybem "Block All Connections" zapory sieciowej


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | Włącz tryb "Block All Incoming Connections", aby odrzucać wszystkie połączenia przychodzące |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | Wyłącz tryb "Block All Incoming Connections", aby zezwolić na dozwolone połączenia |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | Sprawdź bieżący stan trybu "Block All Incoming Connections" |


### x mac fw blockall enable

Włącz tryb "Block All Incoming Connections", aby odrzucać wszystkie połączenia przychodzące


- **Użycie**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

Wyłącz tryb "Block All Incoming Connections", aby zezwolić na dozwolone połączenia


- **Użycie**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

Sprawdź bieżący stan trybu "Block All Incoming Connections"


- **Użycie**:

```sh
x mac fw blockall status
```

### x mac fw app

Zarządzaj aplikacjami w regułach zapory sieciowej


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | Wypisz aplikacje zarządzane przez zaporę sieciową |
| [x mac fw app add](#x-mac-fw-app-add) | Dodaj aplikację do reguł zapory sieciowej |
| [x mac fw app rm](#x-mac-fw-app-rm) | Usuń wskazaną aplikację z reguł zapory sieciowej |


### x mac fw app ls

Wypisz aplikacje zarządzane przez zaporę sieciową


- **Użycie**:

```sh
x mac fw app ls
```

### x mac fw app add

Dodaj aplikację do reguł zapory sieciowej


- **Użycie**:

```sh
x mac fw app add <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka aplikacji |


### x mac fw app rm

Usuń wskazaną aplikację z reguł zapory sieciowej


- **Użycie**:

```sh
x mac fw app rm <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | ścieżka aplikacji |


### x mac fw logging

Zarządzanie dziennikowaniem zapory sieciowej


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | Pokaż bieżący stan i opcje dziennikowania |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | Włącz dziennikowanie |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | Wyłącz dziennikowanie |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | Opcje modyfikacji wpisów dziennika |


### x mac fw logging status

Pokaż bieżący stan i opcje dziennikowania


- **Użycie**:

```sh
x mac fw logging status
```

### x mac fw logging enable

Włącz dziennikowanie


- **Użycie**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

Wyłącz dziennikowanie


- **Użycie**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

Opcje modyfikacji wpisów dziennika


- **Użycie**:

```sh
x mac fw logging opt <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Opcje dziennikowania zapory sieciowej<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

Zarządzaj trybem Stealth Mode zapory sieciowej


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | Sprawdź bieżący stan trybu Stealth Mode |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | Włącz tryb Stealth Mode, aby host nie odpowiadał na ping i niektóre skanowania |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | Wyłącz tryb Stealth Mode |


### x mac fw stealth status

Sprawdź bieżący stan trybu Stealth Mode


- **Użycie**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

Włącz tryb Stealth Mode, aby host nie odpowiadał na ping i niektóre skanowania


- **Użycie**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

Wyłącz tryb Stealth Mode


- **Użycie**:

```sh
x mac fw stealth disable
```