---
url: /de/mod/endlessh.md
---
# x endlessh

Das endlessh-Modul ist ein auf Docker basierendes Wrapper-Modul, das Schnellstart- und Verwaltungsfunktionen für endlessh-go bereitstellt.

endlessh-go (https://github.com/shizunge/endlessh-go) ist ein in Go implementiertes Honigtopf-Werkzeug. Es übernimmt die leistungsstarken Funktionen von endlessh, etwa das Verzögern von Antworten, um böswillige Scanner oder automatisierte Angriffsskripte in einen angehaltenen Zustand zu versetzen und so die Zeit und Ressourcen des Angreifers zu verbrauchen.

Anders als endlessh kann es Prometheus-Metriken und Grafana-Dashboards exportieren und bietet damit eine intuitivere Visualisierung der Angriffsquellen (Benutzer, die das visuelle Dashboard benötigen, finden eine ausführliche Anleitung im Github-Repository von endlessh-go).

## Beispiele

Erstellen und starten eines endlessh-Containers mit der Standardkonfiguration

```sh
x endlessh run
```

Erstellen und starten eines endlessh-Containers mit dem Namen 'test'

```sh
x endlessh run --name test
```

Mit ssh eine Verbindung zum endlessh-Container herstellen, der auf Port 2222 läuft

```sh
x endlessh test
```

Die laufenden Logs des endlessh-Containers anzeigen

```sh
x endlessh log
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x endlessh run](/de/mod/endlessh/run.md) | Den endlessh-Container erstellen und ausführen |
| [x endlessh test](/de/mod/endlessh/test.md) | Mit ssh eine Verbindung zum laufenden endlessh-Container herstellen |
| [x endlessh log](/de/mod/endlessh/log.md) | Die laufenden Logs des endlessh-Containers anzeigen |
| [x endlessh status](/de/mod/endlessh/status.md) | Den Status des endlessh-Containers anzeigen |
| [x endlessh stop](/de/mod/endlessh/stop.md) | endlessh-Container stoppen |
| [x endlessh restart](/de/mod/endlessh/restart.md) | endlessh-Container neu starten |
