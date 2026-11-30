---
url: /de/mod/cwe.md
---
# x cwe

Die CWE-Kommandozeilenschnittstelle, betrieben von x-cmd, lädt den MITRE-CWE-Katalog über curl.


::: tip
- Kein API-Schlüssel erforderlich. Die Daten stammen direkt aus dem öffentlichen MITRE-CWE-Katalog.
- Der erste Aufruf lädt `2000.csv.zip` (~640 KB) herunter und legt es lokal im Cache ab.
- Der zwischengespeicherte Katalog ändert sich selten (30 Tage TTL); mit `x cwe update` erzwingen Sie eine Aktualisierung.
- Der Katalog ist groß (969+ Einträge) — verwenden Sie `x cwe fz` zum interaktiven Durchsuchen oder `x cwe ls --tsv | grep <pattern>` für Skripte.
- Für den vollständigen Datensatz (Beschreibung, verwandte Schwachstellen, Gegenmaßnahmen, Auswirkungen, beobachtete Beispiele) verwenden Sie `x cwe info CWE-NNN`.
:::


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cwe info](/de/mod/cwe/info.md) | Eine oder mehrere CWE-Datensätze über die ID nachschlagen (vollständige Beschreibung, verwandte Schwachstellen, Gegenmaßnahmen, Auswirkungen usw.) |
| [x cwe ls](/de/mod/cwe/ls.md) | Alle zwischengespeicherten CWE-Zeilen streamen. TTY → fzf-Auswahl; Pipe → TSV. Aktualisiert sich automatisch, wenn der Cache veraltet ist (&gt;30 Tage). |
| [x cwe fz](/de/mod/cwe/fz.md) | Interaktiver fzf-Auswahl für alle zwischengespeicherten CWE |
| [x cwe update](/de/mod/cwe/update.md) | Lokalen CWE-Cache von MITRE aktualisieren |
| [x cwe data](/de/mod/cwe/data.md) | Lokalen CWE-Cache verwalten; Pfad, Status und Basis-URL abfragen |
| [x cwe --](/de/mod/cwe/--.md) | `x cwe info` Kurzform — Argument ohne Name als CWE-ID behandeln |
