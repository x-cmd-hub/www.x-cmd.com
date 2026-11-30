---
url: /de/start/maintainer.md
---

# Einführung für Systemadministratoren

## Ein Teil der Motivation für x-cmd kommt aus dem Nachdenken über Betriebsarbeit

Merkmale betrieblicher Systeme:

::::ul
:::li Online-Produkte oder Produkte beim Kunden
- dürfen die lokale Umgebung nicht zu stark in Mitleidenschaft ziehen
- sie versuchen, sicherzustellen, dass Systemkomponenten, die noch normal funktionieren, auch weiterhin normal funktionieren
- um Angriffsfläche und Speicherbedarf beim Deployment zu verringern, sind Produktsysteme meistens schlank gehalten
- Änderungen werden möglichst ohne Privilegien vorgenommen, um die Auswirkungen klein zu halten
:::

:::li Szenarien, die ein Eingreifen im Betrieb erfordern
- Fehlersuche und Debugging sind nötig — dafür braucht es Software-Werkzeuge
- eine schnelle Reaktion ist nötig — Geschwindigkeit und Stabilität widersprechen sich
:::
::::

## Hier stecken mehrere Widersprüche drin

::::ul
:::li Schnelle Reaktion vs. Systemstabilität
:::

:::li Schlanke Produktsysteme vs. Bedarf an umfangreichen Software-Werkzeugen für die Fehlersuche
:::

:::li Keine Privilegien vs. die meisten Paketmanager verlangen eine Installation mit Privilegien
:::
::::

## Der Schlüssel zur Problemlösung ist Ausgewogenheit und vorausschauende Planung

::::ul
:::li Produkt-Release
Bringt einen kleinen Satz an Betriebstools mit
:::

:::li Betriebsteam
Hat seinen eigenen Werkzeugkasten für schnelle Reaktion
:::

:::li Notfallkonzept
Klassifiziert mögliche Systemausfälle im Voraus, richtet SOP-Systeme ein und entwickelt sogar eigene Systeme für den Online-Betrieb
:::
::::

Die genannten Lösungen verlangen, dass Teams ständig Erfahrung sammeln und sie verfeinern — genau hier kommt deine Expertise zum Vorteil.

## Wenn spezialisierte Systeme fehlen oder ausfallen, brauchen Systemadministratoren Werkzeuge

::::ul
:::li Universalität
Werkzeuge, die universell und auf mehreren Plattformen verfügbar sind
:::

:::li Geringe Eingriffstiefe
Beeinträchtigen die Systemstabilität nicht spürbar und lassen sich ohne hohe Eingriffstiefe in das System installieren
:::

:::li Leistungsfähig
Multifunktional und professionell
:::

:::li Einfaches Deployment
Klein, und beim Transfer werden nicht zu viel Bandbreite und Zeit gebraucht
:::
::::

## busybox ist eine ausgezeichnete Wahl; tief beeinflusst von seiner Philosophie geht x-cmd noch einen Schritt weiter

::::ul
:::li Portabilität
Entwickelt in posix shell und awk, mit extrem hoher Portabilität. Die Skriptnatur erhöht die Transparenz; Systemadministratoren vor Ort können ganz leicht temporäre Anpassungen, Erweiterungen und Änderungen vornehmen
:::

:::li Kleine Größe
War einmal ein On-Demand-Download-Skript mit weniger als hundert Zeilen, inzwischen bringt es nur noch 1.09 MB auf die Waage
:::

:::li Keine Privilegien nötig
Pakete werden im Benutzerverzeichnis installiert, ohne Privilegien, mit minimaler Wirkung auf das System. Fast 500 Kommandozeilen-Werkzeuge lassen sich bedarfsgenau herunterladen, dazu hunderte eingebaute Module. Selbst in schlanken alpine-Images lassen sich schnell viele Werkzeuge für die Fehlersuche heranziehen
:::
::::

Betriebsarbeit ist komplex; effizient zwischen den Widersprüchen zu arbeiten ist wie mit Fesseln zu tanzen. x-cmd liefert eine anpassbare Allgemeinlösung für Szenarien, in denen Betriebstools fehlen. Zwar wurden umfangreiche Erweiterungen für andere Arbeitsanforderungen (Entwicklungsszenarien, Cloud-Szenarien, LLM) vorgenommen, die grundlegende Designphilosophie (portabel, keine Privilegien nötig) hat sich jedoch nicht grundlegend geändert. Diese Erweiterungen jenseits der Kernfunktionen haben den Wirkungskreis der Betriebsfähigkeiten ebenfalls vergrößert; Systemadministratoren können über diese Erweiterungen bessere Betriebs-Workflows und Kombinationen ausprobieren.

Zum Beispiel kann x-cmd inzwischen auf openai und gemini zugreifen. Wie Betriebsarbeit durch LLM verstärkt werden kann, ist ein interessantes und lohnenswertes Thema zum Erforschen.
