---
url: /de/mod/hub/site.md
---
# x hub site

KI-Site — Skill-Vorlagen abfragen, KI-generierte Webseiten erstellen und verwalten


::: tip Hub Site Phase 2 verwendet ein Page→Entry-Modell (inkrementelles Anhängen): Vorlage (HTML/CSS) + Daten (Entry-Array) + Bilder.
Typischer AI-Agent-Workflow:
1. `x hub site skill ls` ausführen, um die verfügbaren Skill-Vorlagen zu erhalten
2. `x hub site skill info <skillId>` ausführen, um den Prompt (content), das entrySchema und die Beispiel-HTML-URL des Skills zu erhalten
3. Auf Basis des Skill-Prompts eine einzelne HTML-Datei (oder ein ZIP mit index.html) erzeugen
4. (Optional) Ein templateSchema-JSON nach pageSchema erstellen und über `--data` übergeben
5. `x hub site create --skill <skillId> --title <title> [--data <json>] <file>` ausführen, um die Page zu erstellen
6. Die Share-URL aus der Ausgabe lesen und dem Benutzer anzeigen
7. Später Inhalte mit `x hub site entry add` anhängen; Bilder mit `x hub site media upload` hochladen; Vorlagen mit `x hub site template update` ersetzen



Hinweise:
- Maximal 5MB pro Vorlagen-/Bilddatei; 256KB pro Entry-JSON; 50MB pro ZIP-Freigabepaket
- Ratenbegrenzungen: 10/min create page, 20/min Entry-/Medienoperationen, 5/min Vorlagenaustausch
- Entry-Systemfelder (entryId/createdAt/updatedAt) werden serverseitig erzeugt; gesendete Werte werden ignoriert
- Vorlagendateinamen müssen flach sein; `/`, `\`, `..` sind verboten
:::

::: tip ZIP-Datei-Anforderungen: Wenn ein ZIP hochgeladen wird, muss es index.html als Einstiegsseite enthalten.
Einzelne HTML-Dateien können direkt ohne ZIP hochgeladen werden.
:::

::: tip Der Parameter `--data` in `site create` und `site template update` dient als templateSchema
(ein JSON-String) für die Metadaten des Seiten-Templates; er ist optional. Entry-Felder werden über

`site entry add --field key=value` übergeben und müssen dem entrySchema des Skills entsprechen.
:::


## Beispiele

Alle verfügbaren Skill-Vorlagen auflisten

```sh
x hub site skill ls
```

Details von Skill &lt;skillId&gt; anzeigen (einschließlich Prompt und Schema)

```sh
x hub site skill info <skillId>
```

Eine Site (Page) mit einer Skill-Vorlage erstellen und eine HTML/ZIP-Datei hochladen

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Alle Sites auflisten

```sh
x hub site ls
```

Site-Details und Anzahl der Entries anzeigen

```sh
x hub site info <siteId>
```

Einen Entry zur Site &lt;siteId&gt; hinzufügen

```sh
x hub site entry add <siteId> --field text=<hello>
```

Alle Entries der Site &lt;siteId&gt; auflisten

```sh
x hub site entry ls <siteId>
```

Ein Bild zur Site hochladen und einen relativen Pfad für die Verwendung in Entries zurückgeben

```sh
x hub site media upload <siteId> <image>
```

Die Template-Dateien der Site ersetzen (alle Entry-Daten bleiben erhalten)

```sh
x hub site template update <siteId> <file>
```

Site &lt;siteId&gt; löschen

```sh
x hub site rm <siteId>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub site skill](#x-hub-site-skill) | Verfügbare Skill-Vorlagen abfragen. Ein Skill definiert den AI-Prompt (content), das Seitenschema (pageSchema)

und das Eintrag-Schema (entrySchema) für einen Seitentyp. Typische Skills sind Tagebücher, Lebensläufe, Portfolios usw.

Sie müssen vor dem Erstellen einer Page einen Skill auswählen. |
| [x hub site create](#x-hub-site-create) | Eine Page erstellen, indem eine KI-generierte HTML/ZIP-Template-Datei hochgeladen und ein Freigabe-Link erzeugt wird.

Sie müssen zuerst über `x hub site skill ls/info` eine Skill-Vorlage auswählen.

Bei Erfolg werden Page-ID und Freigabe-URL zurückgegeben. Nach dem Erstellen können mit `site entry add` Daten angehängt werden. |
| [x hub site ls](#x-hub-site-ls) | Alle Pages des aktuellen Benutzers mit ID, Titel, Skill, Freigabe-URL und letzter Änderungszeit auflisten |
| [x hub site info](#x-hub-site-info) | Site-Details anzeigen, es werden zurückgegeben:
- Basisinformationen (ID, Titel, Skill, Freigabe-URL)
- templateSchema: Seiten-Template-Konfiguration (wird nur angezeigt, wenn sie beim Erstellen gesetzt wurde)
- entryCount: Gesamtzahl der Entries in der Page
- createdAt / updatedAt |
| [x hub site rm](#x-hub-site-rm) | Eine Site löschen. Soft Delete, der Freigabe-Link wird sofort ungültig. Diese Aktion kann nicht rückgängig gemacht werden. |
| [x hub site template](#x-hub-site-template) | Template-Dateien einer Page verwalten (HTML/CSS usw.). Das Ersetzen des Templates wirkt sich nicht auf vorhandene Entries aus. |
| [x hub site entry](#x-hub-site-entry) | Entries einer Page verwalten (inkrementelle Datensätze). Jeder Entry folgt dem entrySchema des Skills

mit den Kernfeldern des Skills (z. B. text, mood, images) und benutzerdefinierten Feldern; die Systemfelder entryId/createdAt/updatedAt werden serverseitig erzeugt. |
| [x hub site media](#x-hub-site-media) | Bildressourcen einer Page verwalten. Hochgeladene Bilder geben einen relativen Pfad zurück, der in den images-Feldern der Entries oder in Templates referenziert werden kann.

Nur jpeg/png/gif/webp sind erlaubt (SVG ist wegen des XSS-Risikos gesperrt). |


### x hub site skill

Verfügbare Skill-Vorlagen abfragen. Ein Skill definiert den AI-Prompt (content), das Seitenschema (pageSchema)

und das Eintrag-Schema (entrySchema) für einen Seitentyp. Typische Skills sind Tagebücher, Lebensläufe, Portfolios usw.

Sie müssen vor dem Erstellen einer Page einen Skill auswählen.


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x hub site skill ls](#x-hub-site-skill-ls) | Alle verfügbaren Skill-Vorlagen mit Skill-ID, Name, Beschreibung und Kategorie auflisten |
| [x hub site skill info](#x-hub-site-skill-info) | Skill-Details anzeigen, es werden zurückgegeben:
- content: AI-Prompt, der die Seitenerzeugung steuert
- schema: enthält pageSchema (Seitenkonfiguration) und entrySchema (Feldbeschränkungen der Entries mit required, systemFields, properties)
- exampleHtmlUrl: Beispiel-HTML-URL als Stilreferenz |


### x hub site skill ls

Alle verfügbaren Skill-Vorlagen mit Skill-ID, Name, Beschreibung und Kategorie auflisten


- **Beispiele**:

Alle verfügbaren Skill-Vorlagen auflisten

```sh
x hub site skill ls
```

Alle Skill-Vorlagen im JSON-Format auflisten

```sh
x hub site skill ls --json
```

- **Verwendung**:

```sh
x hub site skill ls
```

### x hub site skill info

Skill-Details anzeigen, es werden zurückgegeben:
- content: AI-Prompt, der die Seitenerzeugung steuert
- schema: enthält pageSchema (Seitenkonfiguration) und entrySchema (Feldbeschränkungen der Entries mit required, systemFields, properties)
- exampleHtmlUrl: Beispiel-HTML-URL als Stilreferenz


- **Beispiele**:

Details des Skills &lt;skillId&gt; anzeigen (einschließlich AI-Prompt und Schema)

```sh
x hub site skill info <skillId>
```

- **Verwendung**:

```sh
x hub site skill info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Skill-ID (aus skill ls) |


### x hub site create

Eine Page erstellen, indem eine KI-generierte HTML/ZIP-Template-Datei hochgeladen und ein Freigabe-Link erzeugt wird.

Sie müssen zuerst über `x hub site skill ls/info` eine Skill-Vorlage auswählen.

Bei Erfolg werden Page-ID und Freigabe-URL zurückgegeben. Nach dem Erstellen können mit `site entry add` Daten angehängt werden.


- **Beispiele**:

Eine Page mit einer Skill-Vorlage erstellen und eine Template-Datei hochladen

```sh
x hub site create --skill <skillId> --title <title> <file>
```

Eine Page mit templateSchema erstellen

```sh
x hub site create --skill <skillId> --title <title> --data <json> <file>
```

- **Verwendung**:

```sh
x hub site create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lokaler Pfad zur HTML- oder ZIP-Datei. HTML direkt hochladen oder mehrere Dateien als ZIP packen (muss index.html enthalten). Maximal 5MB. |


### x hub site ls

Alle Pages des aktuellen Benutzers mit ID, Titel, Skill, Freigabe-URL und letzter Änderungszeit auflisten


- **Beispiele**:

Alle Sites auflisten

```sh
x hub site ls
```

Alle Sites im JSON-Format auflisten

```sh
x hub site ls --json
```

- **Verwendung**:

```sh
x hub site ls|list
```

### x hub site info

Site-Details anzeigen, es werden zurückgegeben:
- Basisinformationen (ID, Titel, Skill, Freigabe-URL)
- templateSchema: Seiten-Template-Konfiguration (wird nur angezeigt, wenn sie beim Erstellen gesetzt wurde)
- entryCount: Gesamtzahl der Entries in der Page
- createdAt / updatedAt


- **Beispiele**:

Site-Details und Anzahl der Entries anzeigen

```sh
x hub site info <siteId>
```

- **Verwendung**:

```sh
x hub site info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Site-ID (aus `x hub site ls`) |


### x hub site rm

Eine Site löschen. Soft Delete, der Freigabe-Link wird sofort ungültig. Diese Aktion kann nicht rückgängig gemacht werden.


- **Beispiele**:

Site &lt;siteId&gt; löschen

```sh
x hub site rm <siteId>
```

- **Verwendung**:

```sh
x hub site rm|delete <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Site-ID |


### x hub site template

Template-Dateien einer Page verwalten (HTML/CSS usw.). Das Ersetzen des Templates wirkt sich nicht auf vorhandene Entries aus.


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x hub site template update](#x-hub-site-template-update) | Template-Dateien einer Page ersetzen (alle Entry-Daten bleiben erhalten). Eine aktualisierte templateSchema kann mitgeschickt werden.

Der Name des FormData-Feldes ist der Template-Dateiname (index.html, style.css usw.); Pfadtrenner sind verboten. |


### x hub site template update

Template-Dateien einer Page ersetzen (alle Entry-Daten bleiben erhalten). Eine aktualisierte templateSchema kann mitgeschickt werden.

Der Name des FormData-Feldes ist der Template-Dateiname (index.html, style.css usw.); Pfadtrenner sind verboten.


- **Beispiele**:

Site-Template ersetzen, Entries bleiben erhalten

```sh
x hub site template update <siteId> <file>
```

Template ersetzen und templateSchema aktualisieren

```sh
x hub site template update --data <json> <siteId> <file>
```

- **Verwendung**:

```sh
x hub site template update <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Site-ID |
| `#2` | Pfad zur neuen HTML/ZIP-Template-Datei (index.html erforderlich). Maximal 5MB. |


### x hub site entry

Entries einer Page verwalten (inkrementelle Datensätze). Jeder Entry folgt dem entrySchema des Skills

mit den Kernfeldern des Skills (z. B. text, mood, images) und benutzerdefinierten Feldern; die Systemfelder entryId/createdAt/updatedAt werden serverseitig erzeugt.


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x hub site entry add](#x-hub-site-entry-add) | Einen Entry an eine Page anhängen. Felder über `--field key=value` übergeben (wiederholbar);

die Felder müssen dem entrySchema des Skills entsprechen. |
| [x hub site entry ls](#x-hub-site-entry-ls) | Alle Entries einer Page auflisten (neueste zuerst nach createdAt) |
| [x hub site entry update](#x-hub-site-entry-update) | Einen Entry teilweise aktualisieren (wird in den ursprünglichen eingemerkt). Systemfelder (entryId/createdAt) können nicht überschrieben werden; updatedAt wird aktualisiert. |
| [x hub site entry rm](#x-hub-site-entry-rm) | Einen Entry löschen |


### x hub site entry add

Einen Entry an eine Page anhängen. Felder über `--field key=value` übergeben (wiederholbar);

die Felder müssen dem entrySchema des Skills entsprechen.


- **Beispiele**:

Einen Entry mit text=hello hinzufügen

```sh
x hub site entry add <siteId> --field text=hello
```

Einen Entry mit mehreren Feldern hinzufügen

```sh
x hub site entry add <siteId> --field text=hello --field mood=calm
```

- **Verwendung**:

```sh
x hub site entry add|create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Site-ID |


### x hub site entry ls

Alle Entries einer Page auflisten (neueste zuerst nach createdAt)


- **Beispiele**:

Alle Entries der Site auflisten

```sh
x hub site entry ls <siteId>
```

Entries im JSON-Format auflisten

```sh
x hub site entry ls --json <siteId>
```

- **Verwendung**:

```sh
x hub site entry ls|list <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Site-ID |


### x hub site entry update

Einen Entry teilweise aktualisieren (wird in den ursprünglichen eingemerkt). Systemfelder (entryId/createdAt) können nicht überschrieben werden; updatedAt wird aktualisiert.


- **Beispiele**:

Das Feld mood der angegebenen Entry aktualisieren

```sh
x hub site entry update <siteId> <entryId> --field mood=calm
```

- **Verwendung**:

```sh
x hub site entry update <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Site-ID |
| `#2` | Entry-ID |


### x hub site entry rm

Einen Entry löschen


- **Beispiele**:

Die angegebene Entry löschen

```sh
x hub site entry rm <siteId> <entryId>
```

- **Verwendung**:

```sh
x hub site entry rm|delete <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Site-ID |
| `#2` | Entry-ID |


### x hub site media

Bildressourcen einer Page verwalten. Hochgeladene Bilder geben einen relativen Pfad zurück, der in den images-Feldern der Entries oder in Templates referenziert werden kann.

Nur jpeg/png/gif/webp sind erlaubt (SVG ist wegen des XSS-Risikos gesperrt).


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x hub site media upload](#x-hub-site-media-upload) | Ein Bild zur Page hochladen und imageId sowie relativen Pfad zurückgeben |


### x hub site media upload

Ein Bild zur Page hochladen und imageId sowie relativen Pfad zurückgeben


- **Beispiele**:

Ein Bild hochladen und den relativen Pfad erhalten

```sh
x hub site media upload <siteId> <image>
```

- **Verwendung**:

```sh
x hub site media upload|put <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Site-ID |
| `#2` | Lokaler Bilddateipfad (jpeg/png/gif/webp), max. 5MB |
