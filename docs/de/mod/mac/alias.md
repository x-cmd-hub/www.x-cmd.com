---
url: /de/mod/mac/alias.md
---
# x mac alias

Einen Alias für den Befehl `x mac` festlegen

## Beispiele

Die Alias-Funktion aktivieren, auf mcli setzen und künftig mcli anstelle von x mac verwenden

```sh
x mac alias enable mcli
```

Die Alias-Funktion aktivieren; ohne Parameter wird standardmäßig m verwendet, und künftig kann m anstelle von x mac verwendet werden

```sh
x mac alias enable
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac alias status](#x-mac-alias-status) | Den aktuellen Alias-Status des Befehls `x mac` prüfen |
| [x mac alias enable](#x-mac-alias-enable) | Einen Alias für den Befehl `x mac` festlegen und aktivieren |
| [x mac alias disable](#x-mac-alias-disable) | Den gesetzten Alias deaktivieren |


### x mac alias status

Den aktuellen Alias-Status des Befehls `x mac` prüfen


- **Verwendung**:

```sh
x mac alias status
```

### x mac alias enable

Einen Alias für den Befehl `x mac` festlegen und aktivieren


- **Verwendung**:

```sh
x mac alias enable <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Alias |


### x mac alias disable

Den gesetzten Alias deaktivieren


- **Verwendung**:

```sh
x mac alias disable
```