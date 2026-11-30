---
url: /de/mod/starship/feature.md
---
# x starship feature

Funktionen des aktuellen Themes verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x starship feature use](#x-starship-feature-use) | Globale Theme-Funktion festlegen. Wird die Terminalumgebung nicht angegeben, wird der Wert der Standard-Terminalumgebung geändert. |
| [x starship feature cat](#x-starship-feature-cat) | Globale Feature-Konfigurationsdatei anzeigen |
| [x starship feature get](#x-starship-feature-get) | Wert der angegebenen Funktion in der aktuellen Umgebung abrufen |


### x starship feature use

Globale Theme-Funktion festlegen. Wird die Terminalumgebung nicht angegeben, wird der Wert der Standard-Terminalumgebung geändert.


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x starship feature use zshplugin](#x-starship-feature-use-zshplugin) | Standard-Zsh-Plugins laden (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config) |


### x starship feature use zshplugin

Standard-Zsh-Plugins laden (zsh-syntax-highlighting、zsh-autosuggestions、zsh-config)


- **Verwendung**:

```sh
x starship feature use zshplugin <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Strategie<br>`always` &#124; `never` &#124; `auto` |


### x starship feature cat

Globale Feature-Konfigurationsdatei anzeigen


- **Verwendung**:

```sh
x starship feature cat
```

### x starship feature get

Wert der angegebenen Funktion in der aktuellen Umgebung abrufen


- **Verwendung**:

```sh
x starship feature get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Funktion<br>`zshplugin` |
