---
url: /de/mod/shodan/alert.md
---
# x shodan alert

Alarmverwaltung

## Beispiele

Interaktive Benutzeroberfläche zum Anzeigen der Details einer Netzwerkwarnung

```sh
x shodan alert ls
```

Terminaltabelle zum Anzeigen der Details einer Netzwerkwarnung

```sh
x shodan alert ll
```

Warnung anhand der Warnungs-ID löschen

```sh
x shodan alert rm <alert ID>
```

Die dem Alert zugeordnete IP-Adresse auf 1.1.1.1 ändern

```sh
x shodan alert edit <alert ID> 1.1.1.1
```

Details einer Netzwerkwarnung abrufen

```sh
x shodan alert info <alert ID>
```

Eine Shodan-Warnung namens "google" für den Zielhost 8.8.8.8 erstellen. Die Warnung läuft nach 300 Sekunden ab

```sh
x shodan alert create google 8.8.8.8 --expire 300
```

Verfügbare Triggernamen, Zuordnungsregeln und Beschreibungen anzeigen

```sh
x shodan alert trigger ls
```

Daten mit Terminaltabelle anzeigen

```sh
x shodan alert trigger ll
```

Den angegebenen Trigger zur angegebenen &lt;Alert ID&gt; hinzufügen. Dieser Trigger überwacht Port 22 des Zielhosts 8.8.8.8.

```sh
x shodan alert trigger add <Alert ID> <trigger name> 8.8.8.8:22
```

Eine Warnung auslösen, wenn &lt;trigger name&gt; erkannt wird

```sh
x shodan alert trigger enable <Alert ID> <trigger name>
```

Aus der Whitelist entfernen; Benachrichtigungen für den angegebenen Trigger wieder empfangen

```sh
x shodan alert trigger rm <Alert ID> <trigger name>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan alert ls](#x-shodan-alert-ls) | Interaktive Benutzeroberfläche zum Anzeigen der Details einer Netzwerkwarnung |
| [x shodan alert ll](#x-shodan-alert-ll) | Terminaltabelle zum Anzeigen der Details einer Netzwerkwarnung |
| [x shodan alert info](#x-shodan-alert-info) | Details einer Netzwerkwarnung abrufen |
| [x shodan alert create](#x-shodan-alert-create) | Warnung erstellen, um einen Netzwerkbereich zu überwachen |
| [x shodan alert rm](#x-shodan-alert-rm) | Warnung löschen |
| [x shodan alert edit](#x-shodan-alert-edit) | In einer Warnung überwachte Netzwerke bearbeiten |
| [x shodan alert trigger](#x-shodan-alert-trigger) | Trigger-Verwaltung |


### x shodan alert ls

Interaktive Benutzeroberfläche zum Anzeigen der Details einer Netzwerkwarnung


- **Verwendung**:

```sh
x shodan alert ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Ausgabe der Roh-JSON-Daten |
| `--csv` | Ausgabe der Roh-CSV-Daten |
| `--app` | Daten mit interaktiver Benutzeroberfläche anzeigen |


### x shodan alert ll

Terminaltabelle zum Anzeigen der Details einer Netzwerkwarnung


- **Verwendung**:

```sh
x shodan alert ll
```

### x shodan alert info

Details einer Netzwerkwarnung abrufen


- **Verwendung**:

```sh
x shodan alert info [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine Warnungs-ID |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Ausgabe der Roh-JSON-Daten |
| `--csv` | Ausgabe der Roh-CSV-Daten |
| `--app` | Daten mit Terminaltabelle anzeigen |


### x shodan alert create

Warnung erstellen, um einen Netzwerkbereich zu überwachen


- **Verwendung**:

```sh
x shodan alert create [FLAGS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name der Warnung |
| `#2` | IP-Adresse |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--expire` | Anzahl der Sekunden, die die Warnung aktiv bleiben soll |
| `--json` | Ausgabe der Roh-JSON-Daten |
| `--app` | Daten im YAML-Format anzeigen |


### x shodan alert rm

Warnung löschen


- **Verwendung**:

```sh
x shodan alert rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine Warnungs-ID |


### x shodan alert edit

In einer Warnung überwachte Netzwerke bearbeiten


- **Verwendung**:

```sh
x shodan alert edit|ed [FLAGS] <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine Warnungs-ID |
| `#2` | IP-Adresse |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Ausgabe der Roh-JSON-Daten |
| `--app` | Den angegebenen Dienst ignorieren, wenn er zum Trigger passt. |


### x shodan alert trigger

Trigger-Verwaltung


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x shodan alert trigger add](#x-shodan-alert-trigger-add) | Zur Whitelist hinzufügen; den angegebenen Dienst ignorieren, wenn er zum Trigger passt. |
| [x shodan alert trigger rm](#x-shodan-alert-trigger-rm) | Aus der Whitelist entfernen; Benachrichtigungen für den angegebenen Trigger wieder empfangen |
| [x shodan alert trigger enable](#x-shodan-alert-trigger-enable) | Trigger aktivieren; Benachrichtigungen erhalten, wenn der angegebene Trigger erfüllt ist |
| [x shodan alert trigger disable](#x-shodan-alert-trigger-disable) | Trigger deaktivieren; Benachrichtigungen für den angegebenen Trigger einstellen |
| [x shodan alert trigger ls](#x-shodan-alert-trigger-ls) | Liste der verfügbaren Trigger abrufen |
| [x shodan alert trigger ll](#x-shodan-alert-trigger-ll) | Daten mit Terminaltabelle anzeigen |


### x shodan alert trigger add

Zur Whitelist hinzufügen; den angegebenen Dienst ignorieren, wenn er zum Trigger passt.


- **Verwendung**:

```sh
x shodan alert trigger add <#1> <#2> <#3>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine Warnungs-ID |
| `#2` | Name des Triggers |
| `#3` | Dienst im Format "ip:port" angegeben (z. B. "1.1.1.1:80") |


### x shodan alert trigger rm

Aus der Whitelist entfernen; Benachrichtigungen für den angegebenen Trigger wieder empfangen


- **Verwendung**:

```sh
x shodan alert trigger rm <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine Warnungs-ID |
| `#2` | Name des Triggers |


### x shodan alert trigger enable

Trigger aktivieren; Benachrichtigungen erhalten, wenn der angegebene Trigger erfüllt ist


- **Verwendung**:

```sh
x shodan alert trigger enable <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine Warnungs-ID |
| `#2` | Name des Triggers |


### x shodan alert trigger disable

Trigger deaktivieren; Benachrichtigungen für den angegebenen Trigger einstellen


- **Verwendung**:

```sh
x shodan alert trigger disable <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine Warnungs-ID |
| `#2` | Name des Triggers |


### x shodan alert trigger ls

Liste der verfügbaren Trigger abrufen


- **Verwendung**:

```sh
x shodan alert trigger ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Ausgabe der Roh-JSON-Daten |
| `--csv` | Ausgabe der Roh-CSV-Daten |
| `--app` | Daten mit interaktiver Benutzeroberfläche anzeigen |


### x shodan alert trigger ll

Daten mit Terminaltabelle anzeigen


- **Verwendung**:

```sh
x shodan alert trigger ll
```