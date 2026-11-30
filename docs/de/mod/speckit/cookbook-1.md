---
url: /de/mod/speckit/cookbook-1.md
---

# x speckit: Spezifikationen steuern die KI, hochwertige Software effizient bauen

Spec kit ist ein Open-Source-Toolkit, das Entwicklern hilft, mit der Methodik "Spec-Driven Development" (SDD) schneller hochwertige Software zu bauen. In klassischen Entwicklungsmodellen steht der Code im Mittelpunkt, während die Spezifikation oft erst nach dem Programmieren einsortiert wird. Spec kit dreht das um: Die "Spezifikation" wird zu ausführbaren Kernartefakten erhoben, aus denen direkt funktionierende Implementierungen entstehen. So können sich Entwickler stärker auf Produktszenarien und planbare Ergebnisse konzentrieren, statt jede Zeile Code von Grund auf zu schreiben.

x speckit ist eine intelligente Erweiterungsschicht für Spec kit. Sie erkennt automatisch, ob du Spec kit installiert hast, und lädt es bei Bedarf passend zu deiner Systemumgebung herunter und installiert es.

## Projekt initialisieren

Für ein neues Projekt führst du den Befehl `init` aus:

```bash
x speckit init <project_name>
```

Ersetze `<project_name>` durch deinen Projektnamen, und Spec kit führt dich durch die Auswahl der AI Agents. Alternativ kannst du den Projektnamen weglassen, um das Projekt direkt im aktuellen Verzeichnis zu initialisieren:

```bash
x speckit init
```

Nach der Initialisierung werden Verzeichnisse wie `.specify/`, `templates/`, `specs/`, `scripts/` und zugehörige Vorlagen erzeugt. Diese Vorlagen injizieren automatisch eine ganze Reihe von `/speckit.*` Slash-Befehlen für die KI-Tools.

## Mit dem AI Agent arbeiten

Wenn du den AI Agent im Projektverzeichnis gestartet hast, kannst du die KI-Tools mit `/speckit.*` Befehlen durch die spezifikationsgetriebene Entwicklung führen.

### Projektregeln festlegen

Das ist der Ausgangspunkt des gesamten Prozesses: Hier legst du unerschütterliche, globale Prinzipien und Randbedingungen für das Projekt fest.

- **Befehl**: `/speckit.constitution`
- **Zweck**: Definiert die "Gesetze" innerhalb des Projektumfangs – nicht verhandelbare Prinzipien, denen das LLM unter allen Umständen folgen muss. Zum Beispiel Einschränkungen des Tech-Stacks, Dependency-Management, Dateiformate usw.
- **Beispiel-Prompt**:

    ```bash
    /speckit.constitution Dies ist eine persönliche Blog-Website, die leichtgewichtig und schnell bleiben soll.
    Alle Artikelinhalte müssen im Markdown-Format geschrieben sein.
    Website-Konfiguration oder Metadaten (wie Tags, Kategorien) sollten im JSON-Format gespeichert werden.
    Große Frontend-Frameworks (wie React, Vue) sollten nicht eingeführt werden; natives HTML, CSS und JavaScript haben Vorrang.
    ```

- **Ausgabe**: Erzeugt eine Datei `constitution.md` im Verzeichnis `.specify/memory/` mit den festgelegten Kernprinzipien.

### Projektanforderungen angeben

Aufbauend auf der Verfassung beschreiben wir die funktionalen Anforderungen des Projekts im Detail.

- **Befehl**: `/speckit.specify`
- **Zweck**: Erzeugt aus der natürlichsprachlichen Beschreibung des Nutzers ein strukturiertes Spezifikationsdokument mit User Stories, funktionalen Anforderungen, Erfolgskriterien usw. Dieses Dokument konzentriert sich rein auf die Funktionalität, ohne die technische Umsetzung einzubeziehen.
- **Beispiel-Prompt**:

    ```bash
    /speckit.specify Ich möchte eine persönliche Blog-Website erstellen.
    Die Startseite soll die neuesten 10 Artikel in Listenform anzeigen, wobei jeder Artikel Titel, Zusammenfassung und Veröffentlichungsdatum zeigt.
    Artikel sollen Tag-Funktionen unterstützen, um sie leicht zu kategorisieren und zu filtern.
    Der Designstil soll sauber und modern sein, ein helles Theme verwenden und das Leseerlebnis in den Vordergrund stellen.
    Ein Klick auf die Artikeltitel soll zur Volltextseite navigieren, wobei unten auf der Seite verwandte Artikelempfehlungen mit denselben Tags angezeigt werden.
    ```

- **Ausgabe**: Erzeugt die Datei `spec.md` als Grundlage für alle weiteren Schritte und legt zusätzlich die Datei `checklists/requirements.md` an.

### Technische Details festlegen

Wenn die funktionalen Anforderungen klar sind, lässt sich die technische Umsetzung planen.

- **Befehl**: `/speckit.plan`
- **Zweck**: Erzeugt auf Basis von `spec.md` und der vom Nutzer vorgegebenen technischen Richtung einen detaillierten technischen Plan. Dazu gehören Technologieauswahl, Dateistruktur, Datenmodelle, API-Verträge usw.
- **Beispiel-Prompt**:

    ```bash
    /speckit.plan Wir verwenden ein einfaches Node.js-Skript, um diese statische Website zu bauen.
    Die Artikel werden als Markdown-Dateien im Verzeichnis `content/posts/` abgelegt.
    Schreibe zehn Artikel rund um die Analyse des Quellcodes des yazi-Projekts, zum Testen.
    Das Build-Skript muss Markdown-Dateien lesen und in HTML umwandeln können.
    Die erzeugten statischen Dateien (HTML, CSS, JS) werden in das Verzeichnis `dist/` ausgegeben und können direkt ausgeliefert werden.
    ```

- **Ausgabe**: Erzeugt `plan.md`, `research.md`, `data-model.md` und `contracts/README.md` und erläutert damit im Detail den technischen Umsetzungsplan.

### Aufgaben erzeugen

Zerlege den großen Plan in konkrete Aufgaben, die das LLM Schritt für Schritt ausführen kann.

- **Befehl**: `/speckit.tasks`
- **Zweck**: Fasst alle Informationen aus `constitution`, `spec.md` und `plan.md` zusammen und erzeugt eine geordnete, ausführbare Aufgabenliste. Das ist der direkte Instruktionssatz, mit dem das LLM das Projekt umsetzt.
- **Ausgabe**: Erzeugt die Datei `tasks.md`, in der die Aufgaben nach User Stories gruppiert und sortiert sind, damit die Umsetzung logisch bleibt.

### Umsetzung

Alle Vorbereitungen sind abgeschlossen, jetzt beginnt die eigentliche Implementierung.

- **Befehl**: `/speckit.implement`
- **Zweck**: Weist das LLM an, die Aufgabenliste in `tasks.md` strikt zu befolgen und den Code Schritt für Schritt zu erzeugen und zu ändern, bis das gesamte Projekt fertig ist.
- **Ausgabe**: Die Quellcodedateien des Projekts.
