---
url: /de/mod/advise/man.md
---
# x advise man

advise-jso-Dateien von x-cmd/advise und bash/zsh-completion verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x advise man ls](#x-advise-man-ls) | Die Liste der vom aktuellen x-cmd/advise und completion unterstützten VOLLSTÄNDIGKEITsbefehle anzeigen |
| [x advise man update](#x-advise-man-update) | Nach Updates für das x-cmd/advise- und completion-Paket suchen |
| [x advise man rm](#x-advise-man-rm) | Die in x-cmd/advise oder bash/zsh-completion angegebenen VOLLSTÄNDIGKEITsdateien entfernen |
| [x advise man which](#x-advise-man-which) | Den in x-cmd/advise oder bash/zsh-completion angegebenen VOLLSTÄNDIGKEITsdateipfad zurückgeben |
| [x advise man load](#x-advise-man-load) | Befehlsvervollständigung mit x-cmd/advise oder bash/zsh-completion laden |


### x advise man ls

Die Liste der vom aktuellen x-cmd/advise und completion unterstützten VOLLSTÄNDIGKEITsbefehle anzeigen



::: warning
Wenn BASH_VERSION kleiner als 4.2 ist, kann bash-completion nicht verwendet werden
:::


- **Verwendung**:

```sh
x advise man ls
```

### x advise man update

Nach Updates für das x-cmd/advise- und completion-Paket suchen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x advise man update x-cmd](#x-advise-man-update-x-cmd) | Erzwungene Aktualisierung lädt das x-cmd/advise-Paket herunter |
| [x advise man update completion](#x-advise-man-update-completion) | Erzwungene Aktualisierung lädt das bash/zsh-completion-Paket herunter |
| [x advise man update all](#x-advise-man-update-all) | Erzwungene Aktualisierung lädt das x-cmd/advise- und bash/zsh-completion-Paket herunter |


### x advise man update x-cmd

Erzwungene Aktualisierung lädt das x-cmd/advise-Paket herunter


- **Verwendung**:

```sh
x advise man update x-cmd
```

### x advise man update completion

Erzwungene Aktualisierung lädt das bash/zsh-completion-Paket herunter


- **Verwendung**:

```sh
x advise man update completion
```

### x advise man update all

Erzwungene Aktualisierung lädt das x-cmd/advise- und bash/zsh-completion-Paket herunter


- **Verwendung**:

```sh
x advise man update all
```

### x advise man rm

Die in x-cmd/advise oder bash/zsh-completion angegebenen VOLLSTÄNDIGKEITsdateien entfernen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x advise man rm x-cmd](#x-advise-man-rm-x-cmd) | Die in x-cmd/advise angegebene VOLLSTÄNDIGKEITsdatei entfernen |
| [x advise man rm completion](#x-advise-man-rm-completion) | Die in bash/zsh-completion angegebene VOLLSTÄNDIGKEITsdatei entfernen |


### x advise man rm x-cmd

Die in x-cmd/advise angegebene VOLLSTÄNDIGKEITsdatei entfernen


- **Verwendung**:

```sh
x advise man rm x-cmd <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | x-cmd/advise-VOLLSTÄNDIGKEITsdatei |


### x advise man rm completion

Die in bash/zsh-completion angegebene VOLLSTÄNDIGKEITsdatei entfernen


- **Verwendung**:

```sh
x advise man rm completion <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | bash/zsh-completion-VOLLSTÄNDIGKEITsdatei |


### x advise man which

Den in x-cmd/advise oder bash/zsh-completion angegebenen VOLLSTÄNDIGKEITsdateipfad zurückgeben



::: warning
Wenn BASH_VERSION kleiner als 4.2 ist, kann bash-completion nicht verwendet werden
:::


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x advise man which x-cmd](#x-advise-man-which-x-cmd) | Den in x-cmd/advise angegebenen VOLLSTÄNDIGKEITsdateipfad zurückgeben |
| [x advise man which completion](#x-advise-man-which-completion) | Den in bash/zsh-completion angegebenen VOLLSTÄNDIGKEITsdateipfad zurückgeben |


### x advise man which x-cmd

Den in x-cmd/advise angegebenen VOLLSTÄNDIGKEITsdateipfad zurückgeben



::: tip
Mit `x advise man ls x-cmd` kann angezeigt werden, welche x-cmd/advise-Befehle über VOLLSTÄNDIGKEIT verfügen
:::


- **Verwendung**:

```sh
x advise man which x-cmd <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | x-cmd/advise-VOLLSTÄNDIGKEITsdatei |


### x advise man which completion

Den in bash/zsh-completion angegebenen VOLLSTÄNDIGKEITsdateipfad zurückgeben



::: tip
Mit `x advise man ls completion` kann angezeigt werden, welche bash/zsh-completion-Befehle über VOLLSTÄNDIGKEIT verfügen
:::


- **Verwendung**:

```sh
x advise man which completion <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | bash/zsh-completion-VOLLSTÄNDIGKEITsdatei |


### x advise man load

Befehlsvervollständigung mit x-cmd/advise oder bash/zsh-completion laden



::: warning
Wenn BASH_VERSION kleiner als 4.2 ist, kann bash-completion nicht verwendet werden
:::


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x advise man load x-cmd](#x-advise-man-load-x-cmd) | Befehlsvervollständigung mit x-cmd/advise laden |
| [x advise man load completion](#x-advise-man-load-completion) | Befehlsvervollständigung mit bash/zsh-completion laden |
| [x advise man load all](#x-advise-man-load-all) | Befehlsvervollständigung mit x-cmd/advise und bash/zsh-completion laden |


### x advise man load x-cmd

Befehlsvervollständigung mit x-cmd/advise laden


- **Verwendung**:

```sh
x advise man load x-cmd <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | x-cmd/advise-VOLLSTÄNDIGKEITsdatei |


### x advise man load completion

Befehlsvervollständigung mit bash/zsh-completion laden


- **Verwendung**:

```sh
x advise man load completion
```

### x advise man load all

Befehlsvervollständigung mit x-cmd/advise und bash/zsh-completion laden


- **Verwendung**:

```sh
x advise man load all
```