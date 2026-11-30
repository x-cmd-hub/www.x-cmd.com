---
url: /de/mod/mac/fw.md
---
# x mac fw

Die Firewall verwalten

## Beispiele

Firewall-Informationen anzeigen

```sh
x mac fw info
```

Firewall aktivieren

```sh
x mac fw enable
```

Die Raycast-Anwendung zu den Firewall-Regeln hinzufügen

```sh
x mac fw app add /Applications/Raycast.app
```

Stealth Mode aktivieren, um zu verhindern, dass der Host auf Ping und bestimmte Scans antwortet

```sh
x mac fw stealth enable
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac fw info](#x-mac-fw-info) | Firewall-Informationen anzeigen |
| [x mac fw enable](#x-mac-fw-enable) | Firewall aktivieren |
| [x mac fw disable](#x-mac-fw-disable) | Firewall deaktivieren |
| [x mac fw blockall](#x-mac-fw-blockall) | Den Modus "Block All Connections" der Firewall steuern |
| [x mac fw app](#x-mac-fw-app) | Anwendungen in den Firewall-Regeln verwalten |
| [x mac fw logging](#x-mac-fw-logging) | Firewall-Protokollierung verwalten |
| [x mac fw stealth](#x-mac-fw-stealth) | Den Stealth Mode der Firewall verwalten |


### x mac fw info

Firewall-Informationen anzeigen


- **Verwendung**:

```sh
x mac fw info
```

### x mac fw enable

Firewall aktivieren


- **Verwendung**:

```sh
x mac fw enable
```

### x mac fw disable

Firewall deaktivieren


- **Verwendung**:

```sh
x mac fw disable
```

### x mac fw blockall

Den Modus "Block All Connections" der Firewall steuern


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac fw blockall enable](#x-mac-fw-blockall-enable) | Modus "Block All Incoming Connections" aktivieren, um alle eingehenden Verbindungen abzulehnen |
| [x mac fw blockall disable](#x-mac-fw-blockall-disable) | Modus "Block All Incoming Connections" deaktivieren, um zulässige Verbindungen zu erlauben |
| [x mac fw blockall status](#x-mac-fw-blockall-status) | Aktuellen Status des Modus "Block All Incoming Connections" prüfen |


### x mac fw blockall enable

Modus "Block All Incoming Connections" aktivieren, um alle eingehenden Verbindungen abzulehnen


- **Verwendung**:

```sh
x mac fw blockall enable
```

### x mac fw blockall disable

Modus "Block All Incoming Connections" deaktivieren, um zulässige Verbindungen zu erlauben


- **Verwendung**:

```sh
x mac fw blockall disable
```

### x mac fw blockall status

Aktuellen Status des Modus "Block All Incoming Connections" prüfen


- **Verwendung**:

```sh
x mac fw blockall status
```

### x mac fw app

Anwendungen in den Firewall-Regeln verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac fw app ls](#x-mac-fw-app-ls) | Von der Firewall verwaltete Anwendungen auflisten |
| [x mac fw app add](#x-mac-fw-app-add) | Eine Anwendung zu den Firewall-Regeln hinzufügen |
| [x mac fw app rm](#x-mac-fw-app-rm) | Eine angegebene Anwendung aus den Firewall-Regeln entfernen |


### x mac fw app ls

Von der Firewall verwaltete Anwendungen auflisten


- **Verwendung**:

```sh
x mac fw app ls
```

### x mac fw app add

Eine Anwendung zu den Firewall-Regeln hinzufügen


- **Verwendung**:

```sh
x mac fw app add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anwendungspfad |


### x mac fw app rm

Eine angegebene Anwendung aus den Firewall-Regeln entfernen


- **Verwendung**:

```sh
x mac fw app rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anwendungspfad |


### x mac fw logging

Firewall-Protokollierung verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac fw logging status](#x-mac-fw-logging-status) | Aktuellen Protokollierungsstatus und Optionen anzeigen |
| [x mac fw logging enable](#x-mac-fw-logging-enable) | Protokollierung aktivieren |
| [x mac fw logging disable](#x-mac-fw-logging-disable) | Protokollierung deaktivieren |
| [x mac fw logging opt](#x-mac-fw-logging-opt) | Optionen zum Ändern der Protokolleinträge |


### x mac fw logging status

Aktuellen Protokollierungsstatus und Optionen anzeigen


- **Verwendung**:

```sh
x mac fw logging status
```

### x mac fw logging enable

Protokollierung aktivieren


- **Verwendung**:

```sh
x mac fw logging enable
```

### x mac fw logging disable

Protokollierung deaktivieren


- **Verwendung**:

```sh
x mac fw logging disable
```

### x mac fw logging opt

Optionen zum Ändern der Protokolleinträge


- **Verwendung**:

```sh
x mac fw logging opt <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Optionen für die Firewall-Protokollierung<br>`throttled` &#124; `brief` &#124; `detail` |


### x mac fw stealth

Den Stealth Mode der Firewall verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x mac fw stealth status](#x-mac-fw-stealth-status) | Aktuellen Status des Stealth Mode prüfen |
| [x mac fw stealth enable](#x-mac-fw-stealth-enable) | Stealth Mode aktivieren, um zu verhindern, dass der Host auf Ping und bestimmte Scans antwortet |
| [x mac fw stealth disable](#x-mac-fw-stealth-disable) | Stealth Mode deaktivieren |


### x mac fw stealth status

Aktuellen Status des Stealth Mode prüfen


- **Verwendung**:

```sh
x mac fw stealth status
```

### x mac fw stealth enable

Stealth Mode aktivieren, um zu verhindern, dass der Host auf Ping und bestimmte Scans antwortet


- **Verwendung**:

```sh
x mac fw stealth enable
```

### x mac fw stealth disable

Stealth Mode deaktivieren


- **Verwendung**:

```sh
x mac fw stealth disable
```