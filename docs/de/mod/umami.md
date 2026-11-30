---
url: /de/mod/umami.md
---
# x umami

umami-CLI


::: tip Umami Cloud Access-Token abrufen: https://umami.is/docs/cloud/api-key
- Verwenden Sie in der interaktiven Umgebung `x umami init`, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x umami --cfg token=<token>` aus, um ein Access-Token hinzuzufügen.
- V2-API-Endpunkt: https://api.umami.is (Cloud) oder http://&lt;self-hosted&gt;/api (selbst gehostet v2)
:::


## Beispiele

Alle Websites auflisten (Standard: interaktive Tabelle)

```sh
x umami site ls
```

Websites im CSV-Format auflisten

```sh
x umami site ls --csv
```

Websites im TSV-Format auflisten

```sh
x umami site ls --tsv
```

Websites im JSON-Format auflisten

```sh
x umami site ls --json
```

Websites im YAML-Format auflisten

```sh
x umami site ls --yml
```

Eine Website erstellen

```sh
x umami site create mysite example.com
```

Website-Statistiken abrufen

```sh
x umami site stat x-cmd
```

Website-Statistiken als JSON abrufen

```sh
x umami site stat x-cmd --json
```

Seitenaufrufe abrufen

```sh
x umami site pv x-cmd
```

Seitenaufrufe nach Tag abrufen

```sh
x umami site pv x-cmd --unit day
```

Aktive Benutzer jetzt abrufen

```sh
x umami site active x-cmd
```

URL-Statistiken abrufen

```sh
x umami site metric x-cmd --type url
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

Website-Ereignisse abrufen

```sh
x umami site event x-cmd
```

Website zurücksetzen (alle Daten löschen)

```sh
x umami site reset x-cmd
```

Ereignisdaten abrufen

```sh
x umami event ls x-cmd
```

Ereignisfeldstatistiken abrufen

```sh
x umami event field x-cmd
```

Zusammenfassung der Ereignisstatistiken abrufen

```sh
x umami event stat x-cmd
```

Sitzungsstatistiken abrufen

```sh
x umami session stat x-cmd
```

Aktuelle Benutzerinformationen abrufen

```sh
x umami me ls --me
```

Benutzerteams abrufen

```sh
x umami me ls --teams
```

Benutzer-Websites abrufen

```sh
x umami me ls --websites
```

Token und Endpunkt konfigurieren

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

Aktuelle Konfiguration anzeigen

```sh
x umami --cur
```

Interaktive Konfiguration

```sh
x umami init
```

Website unter einem Team erstellen

```sh
x umami site create mysite example.com --teamId <team-id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x umami cfg](/de/mod/umami/cfg.md) | Konfiguration des umami-Moduls verwalten |
| [x umami cur](/de/mod/umami/cur.md) | Umami-Modulkonfiguration zur Verwaltung der aktuellen Sitzung |
| [x umami init](/de/mod/umami/init.md) | Konfiguration über ein interaktives Formular initialisieren |
| [x umami site](/de/mod/umami/site.md) | Verwalten und Nachverfolgen von Website-Vorgängen |
| [x umami event](/de/mod/umami/event.md) | Ereignisdaten abrufen |
| [x umami me](/de/mod/umami/me.md) | Aktuelle Benutzerinformationen, Teams und Websites abrufen |
| [x umami session](/de/mod/umami/session.md) | Sitzungsbezogene Vorgänge |
