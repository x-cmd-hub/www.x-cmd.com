---
url: /de/mod/shodan/scan.md
---
# x shodan scan

Scan-Verwaltung

## Beispiele

Liste aller erstellten Scans mit interaktiver Benutzeroberfläche anzeigen

```sh
x shodan scan ls
```

Liste aller erstellten Scans als Terminaltabelle anzeigen

```sh
x shodan scan ll
```

Scan-Informationen anhand der angegebenen ID abrufen.

```sh
x shodan scan info <scan ID>
```

Alle Ports auflisten, die Shodan im Internet crawlt

```sh
x shodan scan port
```

Alle Protokolle auflisten, die bei On-Demand-Internet-Scans über Shodan verwendet werden können

```sh
x shodan scan protocol
```

Portinformationen für die IP-Adressen 8.8.8.8 und 1.1.1.1 auf den Ports 53/dns-udp und 443/https abrufen

```sh
x shodan scan create 8.8.8.8 1.1.1.1=53/dns-udp,443/https
```

Das Internet mithilfe von Shodan nach dem Port 443 und dem Protokoll https crawlen

```sh
x shodan scan add --protocol https --port 443
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan scan ls](#x-shodan-scan-ls) | Liste aller erstellten Scans mit interaktiver Benutzeroberfläche anzeigen |
| [x shodan scan ll](#x-shodan-scan-ll) | Liste aller erstellten Scans als Terminaltabelle anzeigen |
| [x shodan scan port](#x-shodan-scan-port) | Alle Ports auflisten, die Shodan im Internet crawlt |
| [x shodan scan protocol](#x-shodan-scan-protocol) | Alle Protokolle auflisten, die bei On-Demand-Internet-Scans über Shodan verwendet werden können |
| [x shodan scan info](#x-shodan-scan-info) | Scan-Informationen anhand der angegebenen ID abrufen. |
| [x shodan scan create](#x-shodan-scan-create) | Shodan bitten, eine IP-Adresse/einen Netzblock zu crawlen |
| [x shodan scan add](#x-shodan-scan-add) | Das Internet mithilfe von Shodan nach einem bestimmten Port und Protokoll crawlen |


### x shodan scan ls

Liste aller erstellten Scans mit interaktiver Benutzeroberfläche anzeigen


- **Verwendung**:

```sh
x shodan scan ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Rohdaten im JSON-Format ausgeben |
| `--csv` | Rohdaten im CSV-Format ausgeben |
| `--app` | Daten mit interaktiver Benutzeroberfläche anzeigen |


### x shodan scan ll

Liste aller erstellten Scans als Terminaltabelle anzeigen


- **Verwendung**:

```sh
x shodan scan ll
```

### x shodan scan port

Alle Ports auflisten, die Shodan im Internet crawlt


- **Verwendung**:

```sh
x shodan scan port
```

### x shodan scan protocol

Alle Protokolle auflisten, die bei On-Demand-Internet-Scans über Shodan verwendet werden können


- **Verwendung**:

```sh
x shodan scan protocol
```

### x shodan scan info

Scan-Informationen anhand der angegebenen ID abrufen.


- **Verwendung**:

```sh
x shodan scan info
```

### x shodan scan create

Shodan bitten, eine IP-Adresse/einen Netzblock zu crawlen


- **Verwendung**:

```sh
x shodan scan create <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Eine IP-Adresse angeben |


### x shodan scan add

Das Internet mithilfe von Shodan nach einem bestimmten Port und Protokoll crawlen


- **Verwendung**:

```sh
x shodan scan add [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--protocol` |  | Der Name des Protokolls, das zur Abfrage des Ports verwendet werden soll |
| `--port` |  | Der Port, den Shodan im Internet crawlen soll. |
