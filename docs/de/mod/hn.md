---
url: /de/mod/hn.md
---
# x hn

Durchsuchen Sie Hacker News in der Kommandozeile, standardmäßig werden Top-Beiträge angezeigt. HN- und Artikellinks können mit o und u geöffnet werden

## Beispiele

Beispiel: HN-Top-Beiträge anzeigen

```sh
x hn
```

Beispiel: HN-New-Beiträge anzeigen

```sh
x hn new
```

Beispiel: HN-Best-Beiträge anzeigen

```sh
x hn best
```

Beispiel: HN-Ask-Beiträge anzeigen

```sh
x hn ask
```

Beispiel: HN-Show-Beiträge anzeigen

```sh
x hn show
```

Beispiel: HN-Job-Beiträge anzeigen

```sh
x hn job
```

Beispiel: nodejs auf Hacker News suchen

```sh
x hn : nodejs
```

Beispiel: KI-gestützte Suche nach llama3

```sh
x hn :: llama3
```

Beispiel: Beitrag mit der ID 12345 anzeigen

```sh
x hn item 12345
```

Beispiel: Profil des Benutzers dang anzeigen

```sh
x hn user dang
```

Beispiel: h-Index für den Benutzer dang berechnen

```sh
x hn hi dang
```

Beispiel: Top-Beiträge 11-20 im JSON-Format anzeigen

```sh
x hn top --json 11,20
```

Beispiel: Best-Beiträge im Vorschaumodus anzeigen

```sh
x hn best --preview
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hn new](/de/mod/hn/new.md) | HN-New-Beiträge anzeigen |
| [x hn top](/de/mod/hn/top.md) | HN-Top-Beiträge anzeigen |
| [x hn best](/de/mod/hn/best.md) | HN-Best-Beiträge anzeigen |
| [x hn ask](/de/mod/hn/ask.md) | HN-Ask-Beiträge anzeigen |
| [x hn show](/de/mod/hn/show.md) | HN-Show-Beiträge anzeigen |
| [x hn job](/de/mod/hn/job.md) | HN-Job-Beiträge anzeigen |
| [x hn item](/de/mod/hn/item.md) | Den Inhalt des angegebenen Beitrags anzeigen |
| [x hn user](/de/mod/hn/user.md) | Informationen zu Benutzerdaten anzeigen |
| [x hn hi](/de/mod/hn/hi.md) | H-Index des Benutzers berechnen |
| [x hn init](/de/mod/hn/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x hn cfg](/de/mod/hn/cfg.md) | Konfigurationselemente wie Speicherzeit der Daten, Datenort und Proxy usw. verwalten |
| [x hn cur](/de/mod/hn/cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x hn ddgo](/de/mod/hn/ddgo.md) | Informationen auf der Hacker-News-Website mit DuckDuckGo suchen |
| [x hn ddgoai](/de/mod/hn/ddgoai.md) | Informationen auf der Hacker-News-Website mit DuckDuckGo und KI suchen |
