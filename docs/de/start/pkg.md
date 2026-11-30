---
url: /de/start/pkg.md
---

# Das pkg-Modul und sein Ökosystem

Das anfängliche Ziel war einfach: gängige kleine Werkzeuge in minimalen Systemumgebungen ohne privilegierte Rechte schnell nutzen zu können.

Mit wachsenden Anforderungen kamen weitere Funktionen hinzu:

::::ul
:::li Verwaltung mehrerer Versionen
Unterstützt das Wechseln zwischen mehreren Versionen von Werkzeugen, vergleichbar mit asdf
:::

:::li Plugin-Abhängigkeiten
Unterstützt SQLite-Plugin-Abhängigkeiten
:::

:::li Dynamische Abhängigkeiten
Unterstützt dynamische Abhängigkeiten als Alternative zur statischen Kompilierung
:::

:::li Werkzeuge aus Sprach-Ökosystemen
Unterstützt Werkzeuge aus pip/npm
:::
::::

Aktuell sind mehr als 500 Werkzeuge indexiert. Das Team steht unter erheblichem Wartungsdruck.

## Grundprinzipien

::::ol
:::li Sicherheit und Vertrauen
- Binaries offizieller Projekte haben höchste Priorität
- Selbstkompilierung als zweite Option
- Bei nicht-systematischen Drittanbieter-Quellen vorsichtig bleiben
:::

:::li Keine Doppelung vorhandener Arbeit
- Software auf Systemebene kommt vom System-Paketmanager
- Anwendungen mit komplexer Konfiguration nutzen Container-Images
- Das asdf-Modul ergänzt fehlende Pakete
- Das Modul [install](/de/mod/install.md) ordnet alle Installationswege
:::

:::li Aufgeben
- Projekte mit eingestellter Wartung oder perfekten Alternativen werden fallengelassen
- Die kognitive Belastung der Nutzer verringern
- Falsch aufgenommene Einträge werden entfernt, ohne die Nutzung zu beeinträchtigen
:::
::::

## Positionierung

Betrachte pkg als **Downloader für gängige Werkzeuge und Entwicklungsumgebungen**, nicht als Paketmanager.

| Szenario | Empfohlene Lösung |
|----------|-------------------|
| Ernstzunehmende Produktionsumgebungen | Nativer System-Paketmanager |
| Anwendungen mit komplexer Konfiguration | Container-Ansatz |
| Schnelles Ausprobieren von Werkzeugen | `x <software-name>` |
| Verwaltung von Entwicklungsumgebungen | `x env` |

Nach Bedarf kommen weitere Werkzeuge hinzu. Priorität: Sicherheit > Stabilität > Verfügbarkeit
