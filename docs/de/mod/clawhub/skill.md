---
url: /de/mod/clawhub/skill.md
---
# x clawhub skill

Skill-Verwaltung (suchen/abrufen/veröffentlichen/löschen/übertragen)

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x clawhub skill explore](#x-clawhub-skill-explore) | Neueste Skills durchsuchen |
| [x clawhub skill search](#x-clawhub-skill-search) | ClawHub-Skill-Marktplatz durchsuchen |
| [x clawhub skill get](#x-clawhub-skill-get) | Skill-Details anzeigen |
| [x clawhub skill versions](#x-clawhub-skill-versions) | Alle Versionen eines Skills auflisten |
| [x clawhub skill version](#x-clawhub-skill-version) | Details einer bestimmten Version anzeigen |
| [x clawhub skill scan](#x-clawhub-skill-scan) | Ergebnisse des Skill-Sicherheitsscans abrufen |
| [x clawhub skill file](#x-clawhub-skill-file) | Eine Datei aus einem Skill abrufen |
| [x clawhub skill moderate](#x-clawhub-skill-moderate) | Moderationsstatus eines Skills abrufen |
| [x clawhub skill publish](#x-clawhub-skill-publish) | Ein Skill-Paket veröffentlichen (Anmeldung erforderlich) |
| [x clawhub skill delete](#x-clawhub-skill-delete) | Einen Skill löschen/wiederherstellen (Anmeldung erforderlich) |
| [x clawhub skill rename](#x-clawhub-skill-rename) | Skill-Slug umbenennen (Anmeldung erforderlich) |
| [x clawhub skill merge](#x-clawhub-skill-merge) | Zwei Skills zusammenführen (Anmeldung erforderlich) |
| [x clawhub skill transfer](#x-clawhub-skill-transfer) | Skill-Eigentümerübertragung verwalten (Anmeldung erforderlich) |


### x clawhub skill explore

Neueste Skills durchsuchen


- **Verwendung**:

```sh
x clawhub skill explore [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--limit`, `-n` | Anzahl der Ergebnisse (1-200, Standard: 25) |
| `--sort` | Sortierreihenfolge (Standard: newest) |
| `--cursor` | Seitenzahl-Cursor |
| `--non-suspicious-only` | Nur geprüfte Skills zurückgeben |
| `--json` | Ausgabe im JSON-Format |


### x clawhub skill search

ClawHub-Skill-Marktplatz durchsuchen


- **Verwendung**:

```sh
x clawhub skill search [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Suchbegriff |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--highlighted-only` | Nur hervorgehobene/empfohlene Skills zurückgeben |
| `--non-suspicious-only` | Nur geprüfte Skills zurückgeben |


### x clawhub skill get

Skill-Details anzeigen


- **Verwendung**:

```sh
x clawhub skill get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


### x clawhub skill versions

Alle Versionen eines Skills auflisten


- **Verwendung**:

```sh
x clawhub skill versions [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--limit`, `-n` | Elemente pro Seite |
| `--cursor` | Seitenzahl-Cursor |


### x clawhub skill version

Details einer bestimmten Version anzeigen


- **Verwendung**:

```sh
x clawhub skill version <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |
| `#2` | Versionszeichenfolge |


### x clawhub skill scan

Ergebnisse des Skill-Sicherheitsscans abrufen


- **Verwendung**:

```sh
x clawhub skill scan [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--version` | Version angeben |
| `--tag` | Tag angeben |


### x clawhub skill file

Eine Datei aus einem Skill abrufen


- **Verwendung**:

```sh
x clawhub skill file [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--filepath` | Dateipfad |
| `--version` | Version angeben |
| `--tag` | Tag angeben |


### x clawhub skill moderate

Moderationsstatus eines Skills abrufen


- **Verwendung**:

```sh
x clawhub skill moderate <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


### x clawhub skill publish

Ein Skill-Paket veröffentlichen (Anmeldung erforderlich)


- **Verwendung**:

```sh
x clawhub skill publish [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--slug` | Skill-Slug |
| `--version` | Versionszeichenfolge |
| `--archive` | Pfad zur Archivdatei |


### x clawhub skill delete

Einen Skill löschen/wiederherstellen (Anmeldung erforderlich)


- **Verwendung**:

```sh
x clawhub skill delete|undelete <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


### x clawhub skill rename

Skill-Slug umbenennen (Anmeldung erforderlich)


- **Verwendung**:

```sh
x clawhub skill rename <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Aktueller Slug |
| `#2` | Neuer Slug |


### x clawhub skill merge

Zwei Skills zusammenführen (Anmeldung erforderlich)


- **Verwendung**:

```sh
x clawhub skill merge <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ziel-Skill-Slug |
| `#2` | Quell-Skill-Slug |


### x clawhub skill transfer

Skill-Eigentümerübertragung verwalten (Anmeldung erforderlich)


- **Beispiele**:

Skill-Übertragung starten

```sh
x clawhub skill transfer init my-skill target-user
```

Skill-Übertragung annehmen

```sh
x clawhub skill transfer accept my-skill
```

Eingehende Übertragungen anzeigen

```sh
x clawhub skill transfer incoming
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x clawhub skill transfer init](#x-clawhub-skill-transfer-init) | Übertragung des Skill-Eigentums starten |
| [x clawhub skill transfer accept](#x-clawhub-skill-transfer-accept) | Skill-Übertragung annehmen |
| [x clawhub skill transfer reject](#x-clawhub-skill-transfer-reject) | Skill-Übertragung ablehnen |
| [x clawhub skill transfer cancel](#x-clawhub-skill-transfer-cancel) | Skill-Übertragung abbrechen |
| [x clawhub skill transfer incoming](#x-clawhub-skill-transfer-incoming) | Eingehende Übertragungen auflisten |
| [x clawhub skill transfer outgoing](#x-clawhub-skill-transfer-outgoing) | Ausgehende Übertragungen auflisten |


### x clawhub skill transfer init

Übertragung des Skill-Eigentums starten


- **Verwendung**:

```sh
x clawhub skill transfer init|start <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |
| `#2` | Ziel-Benutzername |


### x clawhub skill transfer accept

Skill-Übertragung annehmen


- **Verwendung**:

```sh
x clawhub skill transfer accept <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


### x clawhub skill transfer reject

Skill-Übertragung ablehnen


- **Verwendung**:

```sh
x clawhub skill transfer reject <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


### x clawhub skill transfer cancel

Skill-Übertragung abbrechen


- **Verwendung**:

```sh
x clawhub skill transfer cancel <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-Slug |


### x clawhub skill transfer incoming

Eingehende Übertragungen auflisten


- **Verwendung**:

```sh
x clawhub skill transfer incoming
```

### x clawhub skill transfer outgoing

Ausgehende Übertragungen auflisten


- **Verwendung**:

```sh
x clawhub skill transfer outgoing
```