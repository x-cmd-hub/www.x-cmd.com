---
url: /de/mod/hub/cookbook-2.md
---

# Dokument fertig? Ein Link zum Teilen — wie ein Blog

Du hast eine Notiz oder ein Tutorial in Markdown fertig geschrieben und willst sie teilen – früher hast du sie einfach geschickt und die anderen sahen ungerenderten Rohtext, das sah unaufgeräumt aus. `x hub file share` verwandelt dein Dokument in eine schöne Webseite mit Inhaltsverzeichnis, Code-Hervorhebung und responsiver Typografie – wie ein persönlicher Blog.

Auf der Leserseite ist keine Installation nötig. Die anderen öffnen einfach den Link und lesen.

## Schnellstart

### Schritt 1: Hochladen (als öffentlich)

```bash
x hub file put --public README.md
```

`--public` macht das Dokument öffentlich zugänglich. Ohne die Option bleiben Dateien privat – externe Links funktionieren dann nicht.

### Schritt 2: Share-Link erzeugen

```bash
x hub file share README.md
```

Gibt eine öffentlich erreichbare URL zurück.

### Schritt 3: Link teilen

Schicke den Link an alle – sie öffnen ihn im Browser und lesen ihn wie einen Blogbeitrag.

Hochgeladene Dokumente lassen sich auch im Web unter [hub.x-cmd.com](https://hub.x-cmd.com) verwalten und ansehen.

## Häufige Fragen

### Q: Welche Formate werden unterstützt?

Markdown-Dateien (`.md`) werden nativ mit richtigen Überschriften, Listen, Codeblöcken und Tabellen dargestellt. Code-Snippets bekommen Syntaxhervorhebung.

### Q: Sind Share-Links dauerhaft?

Links sind standardmäßig dauerhaft. Um eine Ablaufzeit zu setzen:

```bash
x hub file share --expires 3600 README.md   # läuft in 1 Stunde ab
```

### Q: Was ist der Unterschied zwischen privaten und öffentlichen Dokumenten?

- **Private Dokumente**: nur der Kontoinhaber kann darauf zugreifen – Share-Links funktionieren nicht
- **Öffentliche Dokumente** (`--public`): jeder mit dem Share-Link kann sie ansehen

### Q: Wie aktualisiere ich ein geteiltes Dokument?

Lade es mit demselben Dateinamen erneut hoch – der Share-Link bleibt gleich:

```bash
x hub file put --force --public README.md
```

`--force` überschreibt die vorhandene Datei.
