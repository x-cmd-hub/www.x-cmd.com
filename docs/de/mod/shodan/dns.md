---
url: /de/mod/shodan/dns.md
---
# x shodan dns

DNS ansehen

## Beispiele

Alle Subdomains und sonstigen DNS-Einträge für shodan.io abrufen

```sh
x shodan dns domain shodan.io
```

Die in der Liste der IP-Adressen für 8.8.8.8 definierten Hostnamen finden

```sh
x shodan dns rev 8.8.8.8
```

Die IP-Adressen für die angegebenen Hostnamen google.com und facebook.com finden

```sh
x shodan dns res google.com facebook.com
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | Alle Subdomains und sonstigen DNS-Einträge für die angegebene Domain abrufen. Verwendet 1 Query-Guthaben pro Abfrage. |
| [x shodan dns resolve](#x-shodan-dns-resolve) | IP-Adressen für die angegebene Liste von Hostnamen nachschlagen |
| [x shodan dns reverse](#x-shodan-dns-reverse) | Nachschlagen, welche Hostnamen für die angegebene Liste von IP-Adressen definiert wurden |


### x shodan dns domain

Alle Subdomains und sonstigen DNS-Einträge für die angegebene Domain abrufen. Verwendet 1 Query-Guthaben pro Abfrage.


- **Verwendung**:

```sh
x shodan dns domain|d <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine Domain angeben |


### x shodan dns resolve

IP-Adressen für die angegebene Liste von Hostnamen nachschlagen


- **Verwendung**:

```sh
x shodan dns resolve|res <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Einen oder mehrere Hostnamen angeben (z. B. google.com facebook.com) |


### x shodan dns reverse

Nachschlagen, welche Hostnamen für die angegebene Liste von IP-Adressen definiert wurden


- **Verwendung**:

```sh
x shodan dns reverse|rev <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Eine oder mehrere IPs angeben (z. B. 8.8.8.8 1.1.1.1) |
