---
url: /de/mod/arp.md
---
# x arp

Dieses Modul wird verwendet, um die ARP-Cache-Tabelle des lokalen Systems anzuzeigen und unterstützt drei Ausgabeformate: CSV, TSV und TUI-Anwendung.

Die Kopfzeileninformationen für TSV/CSV lauten: ip, mac, if, suspicious, scope, type

## Beispiele

Dies entspricht 'x arp --auto'. In diesem Modus wird der interaktive Modus gestartet, wenn die Standardausgabe an ein Terminal (tty) angeschlossen ist; andernfalls erfolgt die Ausgabe im TSV-Format.

```sh
x arp
```

Alle ARP-Tabellen anzeigen, einschließlich Einträgen in einem unvollständigen Zustand

```sh
x arp --all
```

Die dem MAC-Adresse zugeordneten Hersteller- oder Organisationsinformationen nicht anzeigen

```sh
x arp --no-vendor
```

ARP-Cache-Tabelle im CSV-Format anzeigen

```sh
x arp --csv
```

ARP-Cache-Tabelle im TSV-Format anzeigen

```sh
x arp --tsv
```

ARP-Cache-Tabelle mit der TUI-App ansehen

```sh
x arp --app
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x arp ls](/de/mod/arp/ls.md) | ARP-Tabelle abrufen |
