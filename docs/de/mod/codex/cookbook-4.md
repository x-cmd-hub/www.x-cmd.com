---
url: /de/mod/codex/cookbook-4.md
---

# `x codex skill` - Sammelt das Wissen der Community, damit dein KI-Assistent sofort Parsing- und Automatisierungsfähigkeiten beherrscht.

**Skill** erweitert die Fähigkeiten eines KI-Assistenten. Wenn du das Sprachmodell als „Gehirn“ betrachtest, dann ist der Skill sein „Werkzeugkasten“. Über den Befehl `x codex skill` bekommst du schnell fertige Skills (Dokumenten-Parsing, Code-Analyse, API-Aufrufe und mehr) aus der x-cmd-Community und integrierst sie nahtlos in deinen Workflow.

## Skills entdecken: Das Wissen der Community durchstöbern

Bevor du loslegst, kannst du die fertige Skill-Bibliothek in der x-cmd-Community durchstöbern. Diese Skills wurden für die unterschiedlichsten Produktivitätsszenarien tiefgreifend optimiert.

```bash
# Liste der von der Community geteilten Agent Skills abfragen
x codex skill ll
```

![1](/de/image/mod/codex.4_1.webp)

- Kennungen erkennen: Die Liste zeigt Kennungen wie anthropics/docx (Word-Parsing) oder anthropics/frontend-design (Frontend-Design) und mehr.

- Details ansehen: Mit diesem Befehl findest du schnell den passenden Skill für deine aktuelle Aufgabe.

## Skills installieren: Plug and Play

Wenn du einen Skill findest, der zu deinem Projekt passt, bringt dir der add-Befehl die „Verbesserung per Klick“.

```bash
# Den docx-Tiefenanalyse-Skill zum aktuellen Projekt hinzufügen
x codex skill add anthropics/docx
```

- Automatischer Ablauf: Dieser Befehl legt automatisch ein `.codex/skills`-Verzeichnis an und lädt die zugehörigen Dateien des Skills anthropics/docx hinein.
- Laden ohne Konfiguration: Du musst keine globale Konfiguration anpassen. Wenn du x codex startest, scannt die KI dieses Verzeichnis automatisch und „erwacht“ die passenden Fähigkeiten.

## Skills verwalten: Halte dein Projekt schlank

Wenn dein Projekt weiterwächst, musst du deinen Werkzeugkasten womöglich aufräumen oder aktualisieren.

### Installierte Skills ansehen

Prüfe, welche „Superkräfte“ die KI in der aktuellen Projektumgebung hat:

```bash
x codex skill ls
```

### Unnötige Skills entfernen

Halte dein Projekt aufgeräumt und vermeide Störungen, wenn die KI einfache Aufgaben verarbeitet und zu viele Skills zur Auswahl stehen:

```bash
x codex skill rm anthropics/docx
```

## Häufig gestellte Fragen (FAQ)

### Q1: Kann ich Skills anpassen?

Natürlich! Du musst nur einen Ordner unter `.codex/skills` anlegen und ein Ausführungsskript sowie eine SKILL.md schreiben.

### Q2: Kann ich Skills direkt von einer GitHub-URL hinzufügen?

Der Befehl `x codex skill add` wird stetig weiterentwickelt und künftig auch das direkte Hinzufügen von Skills über eine GitHub-URL oder die Adresse eines privaten Git-Repositories unterstützen.
