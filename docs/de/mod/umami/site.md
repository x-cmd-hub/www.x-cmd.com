---
url: /de/mod/umami/site.md
---
# x umami site

Verwalten und Nachverfolgen von Website-Vorgängen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | Alle nachverfolgten Websites auflisten |
| [x umami site create](#x-umami-site-create) | Eine Website erstellen |
| [x umami site active](#x-umami-site-active) | Ermittelt die Anzahl aktiver Benutzer auf einer Website |
| [x umami site event](#x-umami-site-event) | Ermittelt Ereignisse innerhalb eines bestimmten Zeitbereichs |
| [x umami site pv](#x-umami-site-pv) | Ermittelt Seitenaufrufe innerhalb eines bestimmten Zeitbereichs |
| [x umami site stats](#x-umami-site-stats) | Ermittelt zusammengefasste Website-Statistiken |
| [x umami site metric](#x-umami-site-metric) | Ermittelt Metriken für einen bestimmten Zeitbereich |
| [x umami site reset](#x-umami-site-reset) | Setzt eine Website zurück, indem alle zugehörigen Daten entfernt werden |


### x umami site ls

Alle nachverfolgten Websites auflisten


- **Beispiele**:

Websites auflisten (Standard: interaktiv)

```sh
x umami site ls
```

Als CSV auflisten

```sh
x umami site ls --csv
```

Als TSV auflisten

```sh
x umami site ls --tsv
```

Als JSON auflisten

```sh
x umami site ls --json
```

- **Verwendung**:

```sh
x umami site ls
```

### x umami site create

Eine Website erstellen


- **Beispiele**:

Eine Website erstellen

```sh
x umami site create mysite example.com
```

Website unter einem Team erstellen

```sh
x umami site create mysite example.com --teamId <team-id>
```

Website mit Freigabe-ID erstellen

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **Verwendung**:

```sh
x umami site create <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Name der Website in Umami |
| `#2` | Die vollständige Domäne der nachverfolgten Website |


### x umami site active

Ermittelt die Anzahl aktiver Benutzer auf einer Website


- **Beispiele**:

Aktive Benutzer einer Website abrufen (Standard: interaktive Tabelle)

```sh
x umami site active x-cmd
```

Aktive Benutzer abrufen (Rohdaten)

```sh
x umami site active x-cmd --raw
```

Aktive Benutzer im JSON-Format abrufen

```sh
x umami site active x-cmd --json
```

Aktive Benutzer nach Website-ID abrufen

```sh
x umami site active .id=abc123
```

- **Verwendung**:

```sh
x umami site active <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;websiteId&gt; |


### x umami site event

Ermittelt Ereignisse innerhalb eines bestimmten Zeitbereichs


- **Beispiele**:

Website-Ereignisse abrufen (Standard: interaktive Tabelle)

```sh
x umami site event x-cmd
```

Website-Ereignisse abrufen (Rohdaten)

```sh
x umami site event x-cmd --raw
```

Website-Ereignisse im JSON-Format abrufen

```sh
x umami site event x-cmd --json
```

Ereignisse nach Tag abrufen

```sh
x umami site event x-cmd --unit day
```

Ereignisse im Zeitbereich abrufen

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

Ereignisse mit Zeitzone abrufen

```sh
x umami site event x-cmd --timezone America/New_York
```

- **Verwendung**:

```sh
x umami site event <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;websiteId&gt; |


### x umami site pv

Ermittelt Seitenaufrufe innerhalb eines bestimmten Zeitbereichs


- **Beispiele**:

Seitenaufrufe abrufen (Standard: interaktive Tabelle)

```sh
x umami site pv x-cmd
```

Seitenaufrufe abrufen (Rohdaten)

```sh
x umami site pv x-cmd --raw
```

Seitenaufrufe im JSON-Format abrufen

```sh
x umami site pv x-cmd --json
```

Seitenaufrufe nach Tag abrufen

```sh
x umami site pv x-cmd --unit day
```

Seitenaufrufe nach Monat abrufen

```sh
x umami site pv x-cmd --unit month
```

Seitenaufrufe im Zeitbereich abrufen

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

Seitenaufrufe mit Zeitzone abrufen

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **Verwendung**:

```sh
x umami site pv <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;workflow_id&gt; |


### x umami site stats

Ermittelt zusammengefasste Website-Statistiken


- **Beispiele**:

Website-Statistiken abrufen (Standard: interaktive Tabelle)

```sh
x umami site stat x-cmd
```

Rohformat-Ausgabe abrufen

```sh
x umami site stat x-cmd --raw
```

Statistiken im JSON-Format abrufen

```sh
x umami site stat x-cmd --json
```

Statistiken nach Land filtern

```sh
x umami site stat x-cmd --country CN
```

Statistiken nach Betriebssystem filtern

```sh
x umami site stat x-cmd --os linux
```

- **Verwendung**:

```sh
x umami site stats <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;websiteId&gt; |


### x umami site metric

Ermittelt Metriken für einen bestimmten Zeitbereich


- **Beispiele**:

URL-Statistiken abrufen (Standard: interaktive Tabelle)

```sh
x umami site metric x-cmd --type url
```

URL-Statistiken abrufen (Rohdaten)

```sh
x umami site metric x-cmd --type url --raw
```

Länderverteilung abrufen

```sh
x umami site metric x-cmd --type country
```

Browser-Statistiken abrufen

```sh
x umami site metric x-cmd --type browser
```

Betriebssystem-Statistiken abrufen

```sh
x umami site metric x-cmd --type os
```

Gerätestatistiken abrufen

```sh
x umami site metric x-cmd --type device
```

Referrer-Statistiken abrufen

```sh
x umami site metric x-cmd --type referrer
```

Ereignisstatistiken abrufen

```sh
x umami site metric x-cmd --type event
```

Top-10-URLs abrufen

```sh
x umami site metric x-cmd --type url --limit 10
```

Länderverteilung im Zeitbereich abrufen

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **Verwendung**:

```sh
x umami site metric <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;workflow_id&gt; |


### x umami site reset

Setzt eine Website zurück, indem alle zugehörigen Daten entfernt werden


- **Beispiele**:

Website zurücksetzen (alle Daten löschen)

```sh
x umami site reset x-cmd
```

Website nach ID zurücksetzen

```sh
x umami site reset .id=abc123
```

- **Verwendung**:

```sh
x umami site reset <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Website &lt;name&gt; oder .id=&lt;workflow_id&gt; |
