---
url: /de/mod/shodan/cookbook-1.md
---

# x shodan - Shodan Kommandozeilenschnittstelle

`x shodan` ist eine auf `x-cmd` basierende Kommandozeilenschnittstelle zu Shodan, mit der du die Shodan API bequem nutzen kannst, um Netzwerkinformationen zu suchen und zu analysieren. Sie ist hauptsächlich in posix shell, awk und curl implementiert.

## Erste Konfiguration und API-Key

Bevor du `x shodan` benutzt, brauchst du einen Shodan API Key. Den bekommst du auf der [Shodan Website](https://account.shodan.io/).

Hast du den Key, kannst du ihn auf zwei Arten konfigurieren:

**Methode 1: Interaktive Initialisierung**

Führe den Befehl `x shodan init` aus, und das Programm führt dich durch die Eingabe des API Keys und speichert ihn in der lokalen Konfigurationsdatei.

```bash
x shodan init
```

**Methode 2: Konfiguration über die Kommandozeile**

Mit dem Parameter `--cfg` gibst du den API Key direkt an:

```bash
x shodan --cfg key=<your_API_key>
```

Über `--cfg` kannst du auch einen Proxy konfigurieren:

```bash
x shodan --cfg proxy=<your_proxy_address>
```

Aktuelle Konfiguration anzeigen:

```bash
x shodan --cfg cat
```

## Hauptfunktionen

`x shodan` bietet einen großen Funktionsumfang und deckt die meisten Funktionen der Shodan API ab, unter anderem:

### Host-Informationen suchen

Mit dem Befehl `host` suchst du nach Host-Informationen. Du kannst verschiedene Suchkriterien angeben:

```bash
x shodan host <search_keyword>
```

Zum Beispiel, um alle Hosts mit offenem Port 22 zu finden:

```bash
x shodan host port:22
```

Der Befehl `--|search` ist eine Kurzform von `x shodan host search`:

```bash
x shodan --|search port:22
```

Mit dem Parameter `--facet` gibst du die Attribute an, zu denen du eine Zusammenfassung möchtest:

```bash
x shodan --|search --facet country,os port:22
```

Alle Suchfacetten auflisten:

```bash
x shodan --|search facet
```

Alle filterbaren Optionen für die Suche auflisten:

```bash
x shodan --|search filter
```

### Aktuelle IP-Adresse ermitteln

Mit dem Befehl `ip` oder `myip` bekommst du die externe IP-Adresse des aktuellen Hosts:

```bash
x shodan ip
```

### Internet Database (InternetDB) abfragen

Mit dem Befehl `idb` oder `internetdb` fragst du die Informationen zu einer IP-Adresse aus der Shodan Internet Database ab:

```bash
x shodan idb <IP_address>  # z. B.: x shodan idb 8.8.8.8
```

Wird keine IP-Adresse angegeben, ermittelt das Programm automatisch über `x shodan ip` die externe IP des aktuellen Hosts und fragt damit ab.

### DNS-Abfrage

Mit dem Befehl `dns` fragst du die zu einem Domainnamen gehörige IP-Adresse ab:

```bash
x shodan dns res <domain>  # z. B.: x shodan dns res google.com
```

### Mit DuckDuckGo in Shodan suchen

`x shodan` bietet zwei Kurzbefehle, um DuckDuckGo für die Suche auf der offiziellen Shodan Website zu nutzen:

- `x shodan :|ddgo <keyword>`: Sucht verwandte Informationen auf der offiziellen Shodan Website.
- `x shodan ::|ddai <keyword>`: Nutzt DuckDuckGo und das KI-Modul, um Inhalte rund um die Shodan Software zusammenzufassen.

### Weitere Funktionen

`x shodan` bietet noch viele weitere Funktionen, zum Beispiel:

::::ul
:::li Scan-Verwaltung (scan)
Shodan Scans erstellen, verwalten und ansehen
:::

:::li Netzwerk-Warnungen verwalten (alert)
Netzwerk-Warnungen erstellen, verwalten und ansehen
:::

:::li Trendanalyse (trend)
Die monatliche Auswertung der Shodan-Historien ansehen
:::

:::li CVE-Prüfung (cve)
Prüfen, ob ein bestimmtes Produkt Schwachstellen hat
:::

:::li CPE-Abfrage (cpe)
CPE-2.3-Wörterbuch zu angegebenen Produkten abrufen
:::

:::li Geolokalisierung (geo)
Ping- oder DNS-Abfrage von unterschiedlichen geografischen Standorten
:::

:::li Suchabfrage (query)
Erweiterte Suchabfragen ausführen
:::

:::li Kontoverwaltung (account management)
Kontostatus ansehen, Proxies konfigurieren usw.
:::
::::

## Weitere Informationen

Für detailliertere Anwendungsfälle und Beispiele schau in den Befehl `x shodan --help` oder auf die [x-cmd Dokumentation](https://x-cmd.com/) (wird noch ergänzt).

::: warning
Bitte beachte, dass die Nutzung der Shodan API die Einhaltung ihrer Nutzungsbedingungen und Richtlinien voraussetzt
:::
