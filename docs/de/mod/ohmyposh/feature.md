---
url: /de/mod/ohmyposh/feature.md
---
# x ohmyposh feature

Features des aktuellen Themes verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ohmyposh feature use](#x-ohmyposh-feature-use) | Die globale Theme-Feature festlegen. Wird keine Terminalumgebung angegeben, wird der Wert der Standard-Terminalumgebung geändert. |
| [x ohmyposh feature cat](#x-ohmyposh-feature-cat) | Die globale Feature-Konfigurationsdatei anzeigen |
| [x ohmyposh feature get](#x-ohmyposh-feature-get) | Den Wert der angegebenen Feature in der aktuellen Umgebung abrufen |


### x ohmyposh feature use

Die globale Theme-Feature festlegen. Wird keine Terminalumgebung angegeben, wird der Wert der Standard-Terminalumgebung geändert.


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x ohmyposh feature use zshplugin](#x-ohmyposh-feature-use-zshplugin) | Standard-zsh-Plugins laden (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x ohmyposh feature use zshplugin

Standard-zsh-Plugins laden (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Verwendung**:

```sh
x ohmyposh feature use zshplugin <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x ohmyposh feature cat

Die globale Feature-Konfigurationsdatei anzeigen


- **Verwendung**:

```sh
x ohmyposh feature cat
```

### x ohmyposh feature get

Den Wert der angegebenen Feature in der aktuellen Umgebung abrufen


- **Verwendung**:

```sh
x ohmyposh feature get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Feature<br>`zshplugin` |
