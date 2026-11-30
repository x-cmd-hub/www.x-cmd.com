---
url: /de/mod/speckit.md
---
# x speckit

Ein Erweiterungsmodul für Spec Kit, das entwickelt wurde, um Benutzern zu helfen, schnell die Kernkomponente zu installieren und zu verwenden: die Specify CLI (Befehl: specify).

Spec Kit ist ein Werkzeug für Spec-Driven Development, das Entwickler und KI-Werkzeuge anleitet, den Arbeitsablauf "Anforderung → Plan → Aufgabe → Implementierung" zu standardisieren.

Diese Methodik soll die Unsicherheit des "Bauchgefühl-Programmierens" beseitigen und sicherstellen, dass jeder Schritt des Entwicklungsprozesses eng an den ursprünglichen Zielen ausgerichtet ist und so äußerst vorhersehbare, hochwertige Ergebnisse erzielt werden.

## Beispiele

Im aktuellen Verzeichnis initialisieren (interaktive KI-Auswahl)

```sh
x speckit init
```

Mit dem Claude-Assistenten initialisieren

```sh
x speckit init my-project --ai claude
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x speckit init](/de/mod/speckit/init.md) | Ein neues Specify-Projekt aus der neuesten Vorlage initialisieren (entspricht `x speckit specify init`) |
| [x speckit check](/de/mod/speckit/check.md) | Prüfen, ob alle erforderlichen Tools installiert sind |
| [x speckit specify](/de/mod/speckit/specify.md) | Den Befehl specify verwenden |
