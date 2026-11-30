---
url: /de/mod/dns.md
---
# x dns

Dienstprogramme zur Verwaltung der DNS-Konfiguration (Domain Name System).

Aktuelle DNS-Einstellungen anzeigen, verfügbare DNS-Server auflisten

und den DNS-Cache des Systems aktualisieren.

## Beispiele

Aktuelle DNS-Konfiguration anzeigen

```sh
x dns
```

Detaillierte aktuelle DNS-Einstellungen anzeigen

```sh
x dns current
```

Alle verfügbaren DNS-Server auflisten

```sh
x dns ls
```

DNS-Server im JSON-Format auflisten

```sh
x dns ls --json
```

Die Liste durch eine Pipe leiten (fällt automatisch auf TSV zurück, wenn stdout kein TTY ist)

```sh
x dns ls | cat
```

DNS-Cache des Systems aktualisieren

```sh
x dns refresh
```

DNS-Konfiguration neu laden (Konfiguration neu lesen, ohne sie zu ändern)

```sh
x dns reload
```

Systemweites DNS festlegen (Standardverhalten; scutil / alle Schnittstellen / dreistufiger Fallback unter Linux)

```sh
x dns set 8.8.8.8 1.1.1.1
```

DNS für einen bestimmten Dienst / eine Verbindung / Schnittstelle festlegen

```sh
x dns set Wi-Fi 8.8.8.8 8.8.4.4
```

Direkt nach /etc/resolv.conf schreiben (nur Linux; Container, chroots)

```sh
x dns set --file 8.8.8.8
```

Die Befehle ansehen, ohne sie auszuführen

```sh
x dns set --dry-run 8.8.8.8
```

Systemweites DNS auf DHCP zurücksetzen

```sh
x dns reset
```

Einen bestimmten Dienst / eine Verbindung / Schnittstelle auf DHCP zurücksetzen

```sh
x dns reset Wi-Fi
```

Aktuellen DNS-Zustand als 'home-router' speichern

```sh
x dns backup home-router
```

DNS aus der Sicherung 'home-router' wiederherstellen

```sh
x dns restore home-router
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x dns current](/de/mod/dns/current.md) | Aktuelle DNS-Konfigurationsinformationen anzeigen |
| [x dns ls](/de/mod/dns/ls.md) | Verfügbare DNS-Server-Adressen auflisten |
| [x dns refresh](/de/mod/dns/refresh.md) | DNS-Antwortcache leeren |
| [x dns reload](/de/mod/dns/reload.md) | DNS-Konfiguration neu laden (den Dienst die Konfiguration erneut lesen lassen) |
| [x dns set](/de/mod/dns/set.md) | DNS-Server festlegen (standardmäßig systemweit; bei Angabe eines Ziels zielbezogen) |
| [x dns reset](/de/mod/dns/reset.md) | DNS auf automatische / DHCP-Standardwerte zurücksetzen (systemweit; bei Zielangabe zielbezogen) |
| [x dns backup](/de/mod/dns/backup.md) | Aktuellen DNS-Zustand in einer benannten Sicherung speichern |
| [x dns restore](/de/mod/dns/restore.md) | DNS aus einer früheren Sicherung wiederherstellen |
