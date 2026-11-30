---
url: /de/mod/tping.md
---
# x tping

Dieses Modul nutzt das TCP-Protokoll und verwendet curl, um eine einfache Klartext-TCP-Verbindung von Ihrem lokalen Rechner zum Zielhost und -port herzustellen.


::: tip Um das Problem zu beheben, bei dem Cur-Versionen vor v8.4 und curl.exe unter Windows beim Abrufen von Daten vom Zielhost eine manuelle Trennung der TCP-Verbindung erfordern,
verwenden Sie 'x cosmo curl', um das curl-Binary von cosmo aufzurufen.

Informationen zu cosmo erhalten Sie mit 'x cosmo -h'
:::


## Beispiele

Gibt die Ergebnisse des Pings im Standardmodus aus (ausführlicher Modus, Port 80)

```sh
x tping bing.com
```

Zeigt die Ergebnisse des Pings als Heatmap an

```sh
x tping --heatmap bing.com
```

Zeigt die Ergebnisse des Pings als Balkendiagramm an

```sh
x tping --bar bing.com:80
```

Führt 10 Pings aus und stoppt dann (Anzahl der Pings begrenzen)

```sh
x tping -n 10 bing.com
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tping run](/de/mod/tping/run.md) | Eine TCP-Verbindung senden |
