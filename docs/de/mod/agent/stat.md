---
url: /de/mod/agent/stat.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> stat

[Experimentell] Extrahiert Kosten- und Effizienzstatistiken pro Runde aus AI-Agent-Sitzungsprotokollen


::: tip ⚠️ Experimentelle Funktion
Befehlsname, Unterbefehl-Struktur und Format der Ausgabefelder können in zukünftigen Versionen geändert werden — nicht in Produktionsskripten verwenden.

Feedback willkommen unter https://github.com/x-cmd/x-cmd
:::

::: tip stat extrahiert pro Turn strukturierte Statistiken aus KI-Agenten-Sitzungsprotokollen für Kostenabrechnung und Effizienzprüfung.
Ein Turn = vom Senden einer Nachricht durch den Benutzer bis zur vollständigen Antwort der KI (einschließlich Tool-Call-Schleifen).

Jeder Turn liefert 12 Felder: Input/Output/Thinking/Cache-Tokenzahlen, Anzahl der API-Aufrufe, Wartezeit des Benutzers, human_ratio, human_message (Text der menschlichen Eingabe, semantischer Anker für die Gruppierung nach Aufgabentyp) usw.
:::

::: tip Wählen Sie das Ausgabeformat nach Zielgruppe:
text   menschenlesbar: Zusammenfassung + Modellnutzung + referenzierte Turns + Anomalien + Highlights (Standard)

  brief  kompakt für Menschen: Zusammenfassung auf einem Bildschirm + markierte Anomalien + Trends, für Terminal/Chat-Fenster

  tsv    für KI-Agenten: Kopfzeile + tabulatorgetrennt, alle Felder pro Turn, für awk/Excel

  json   für KI-Agenten: JSON-Array, alle Felder pro Turn, für jq/Skripte
:::

::: tip Zwei Möglichkeiten, eine Sitzung zu finden (sich gegenseitig ausschließend):
&lt;file&gt;          JSONL-Dateipfad direkt übergeben

  --session-id    Sitzungs-UUID übergeben, wird automatisch unter ~/.claude/projects/ aufgelöst

                  sucht zuerst das aus dem cwd abgeleitete Projekt, dann alle Projekte
:::

::: tip
Die Kostenschätzungen erfolgen in CNY. Die integrierte Preisgestaltung deckt die Mainstream-Modelle Claude / DeepSeek / GLM / MiniMax ab.
:::

::: tip Das Unterkommando cross bietet sitzungsübergreifende Statistiken — analysiert mehrere Sitzungs-JSONLs auf einmal und gibt pro Turn Daten aus.
Fügt gegenüber parse eine session_id-Spalte (für Rückverfolgbarkeit) hinzu; unterstützt nur tsv / json (kein text / brief).

KI-Agenten verbrauchen die tsv-Ausgabe, klassifizieren über human_message nach Aufgabe und aggregieren dann mit awk.

Sitzungsauswahl: --session-id id1,id2,... (bestimmte Sitzungen) oder --all (alle Sitzungen, mit optionalen Filtern --since / --until / --project).
:::

::: tip
Das Unterkommando pricing gibt die integrierte Modellpreistabelle aus (CNY/Million Token). KI-Agenten rufen pricing ab, um Einzelpreise zu erhalten, und multiplizieren sie dann mit den Token-Daten von cross zur Kostenschätzung.
:::


## Beispiele

Beispiel: Claude-Code-Sitzung per UUID analysieren (menschenlesbarer Bericht)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Beispiel: JSONL-Datei per Pfad analysieren

```sh
x agent stat parse claude ~/.claude/projects/-Users-me-proj/session.jsonl
```

Beispiel: Kompakte Zusammenfassung als Kontext für KI-Agenten

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Beispiel: TSV für die Bearbeitung mit Excel/awk exportieren

```sh
x agent stat parse claude --session-id <uuid> --format tsv > stats.tsv
```

Beispiel: Alle Turns anzeigen (Standard: nur referenzierte)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Beispiel: Sitzungsübergreifende Statistik — alle Turns der letzten 30 Tage als TSV; KI-Agent gruppiert nach human_message für Aggregation auf Aufgabenebene

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Beispiel: Sitzungsübergreifende Statistik — mehrere Sitzungs-UUIDs angeben, JSON-Ausgabe

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Beispiel: Sitzungsübergreifende Statistik — nach Projekt filtern, mit awk nach Modell aggregieren

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --format tsv | tail -n +2 | awk -F'\t' '{input[$2]+=$3; output[$2]+=$4} END{for(m in input) printf "%s\t%d\t%d\n",m,input[m],output[m]}'
```

Beispiel: Integrierte Modellpreistabelle ausgeben (CNY/Million Token) für die Kostenberechnung durch KI-Agenten

```sh
x agent stat pricing --format tsv
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x agent stat parse](#x-agent-stat-parse) | KI-Agenten-Sitzungsprotokoll analysieren, Statistiken pro Turn extrahieren |
| [x agent stat cross](#x-agent-stat-cross) | Sitzungsübergreifende Statistik — analysiert mehrere Claude-Code-Sitzungen in einen einzigen Turn-Datenstrom mit session_id-Spalte, für die Aufgabenaggregation durch KI-Agenten über human_message |
| [x agent stat pricing](#x-agent-stat-pricing) | Integrierte Modellpreistabelle ausgeben (CNY/Million Token) für die sitzungsübergreifende Kostenberechnung durch KI-Agenten |


### x agent stat parse

KI-Agenten-Sitzungsprotokoll analysieren, Statistiken pro Turn extrahieren


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x agent stat parse claude](#x-agent-stat-parse-claude) | Claude-Code-Sitzungs-JSONL-Datei analysieren |


### x agent stat parse claude

Claude-Code-Sitzungs-JSONL-Datei analysieren


- **Beispiele**:

Beispiel: Per UUID analysieren (am häufigsten, findet Datei automatisch)

```sh
x agent stat parse claude --session-id 16dee4f1-08ba-4964-a7b0-7c0073acc1ef
```

Beispiel: Per Dateipfad analysieren

```sh
x agent stat parse claude ./session.jsonl
```

Beispiel: Kompakte Zusammenfassung für die Nutzung durch KI

```sh
x agent stat parse claude --session-id <uuid> --format brief
```

Beispiel: JSON-Ausgabe + jq, um Modelle pro Turn zu extrahieren

```sh
x agent stat parse claude --session-id <uuid> --format json | jq '.[].model'
```

Beispiel: Inkrementelles Analysieren (erstes 1 MB überspringen)

```sh
x agent stat parse claude --session-id <uuid> --offset 1048576
```

Beispiel: Alle Turns anzeigen (inkl. Housekeeping)

```sh
x agent stat parse claude --session-id <uuid> --all
```

Beispiel: Menschliche Eingaben (Code, Geheimnisse usw.) beim Teilen/Exportieren der Ausgabe ausblenden

```sh
x agent stat parse claude --session-id <uuid> --format tsv --no-human-message
```

- **Verwendung**:

```sh
x agent stat parse claude [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad der Claude-Code-Sitzungs-JSONL-Datei (Alternative zu --session-id) |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--session-id` |  | Claude-Code-Sitzungs-UUID, automatisch unter ~/.claude/projects/ aufgelöst (Alternative zu &lt;file&gt;) |
| `--offset` |  | Byte-Offset für inkrementelles Analysieren (bereits verarbeitete Bytes überspringen) |
| `--format` |  | Ausgabeformat |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--all` | Alle Turns in der Detailtabelle anzeigen (Standard: nur von Anomalien/Highlights referenzierte) |
| `--no-human-message` | human_message-Feld unterdrücken (tsv leere Zelle, json null; Spalten-/Feldstruktur unverändert). Verwenden beim Teilen/Exportieren der Ausgabe — menschliche Eingaben können Code, Geheimnisse oder Geschäftstext enthalten. |


### x agent stat cross

Sitzungsübergreifende Statistik — analysiert mehrere Claude-Code-Sitzungen in einen einzigen Turn-Datenstrom mit session_id-Spalte, für die Aufgabenaggregation durch KI-Agenten über human_message


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x agent stat cross claude](#x-agent-stat-cross-claude) | Mehrere Claude-Code-Sitzungs-JSONL-Dateien analysieren, pro Turn Statistiken mit session_id ausgeben. Nur Formate tsv / json (kein menschenlesbarer Bericht); für die Nutzung durch KI-Agenten konzipiert. |


### x agent stat cross claude

Mehrere Claude-Code-Sitzungs-JSONL-Dateien analysieren, pro Turn Statistiken mit session_id ausgeben. Nur Formate tsv / json (kein menschenlesbarer Bericht); für die Nutzung durch KI-Agenten konzipiert.


- **Beispiele**:

Beispiel: Alle Turns der letzten 30 Tage als TSV; KI-Agent gruppiert nach human_message für Aggregation auf Aufgabenebene

```sh
x agent stat cross claude --all --since $(date -v-30d +%s) --format tsv
```

Beispiel: Mehrere Sitzungen als JSON

```sh
x agent stat cross claude --session-id <uuid1>,<uuid2> --format json
```

Beispiel: Nach Projekt + Zeit filtern

```sh
x agent stat cross claude --all --project='-Users-me-myproj' --since 1778700000 --format tsv
```

Beispiel: Menschliche Eingaben beim Teilen der Ausgabe ausblenden

```sh
x agent stat cross claude --all --format tsv --no-human-message
```

- **Verwendung**:

```sh
x agent stat cross claude [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--session-id` |  | Durch Kommas getrennte Sitzungs-UUIDs (Alternative zu --all) |
| `--since` |  | Unix-Epochen-Sekunden; nur Sitzungen mit erstem Zeitstempel &gt;= diesem Wert (erfordert --all) |
| `--until` |  | Unix-Epochen-Sekunden; nur Sitzungen mit erstem Zeitstempel &lt; diesem Wert (erfordert --all) |
| `--project` |  | Nach exaktem Projektkatalognamen filtern (erfordert --all). Katalogname = Unterverzeichnis unter ~/.claude/projects/ (cwd mit / ersetzt durch -) |
| `--format` |  | Ausgabeformat (nur tsv / json; text / brief nicht unterstützt) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--all` | Alle Sitzungen unter ~/.claude/projects/ einschließen (Alternative zu --session-id) |
| `--no-human-message` | human_message-Feld unterdrücken (tsv leere Zelle, json null; Spalten-/Feldstruktur unverändert). Verwenden beim Teilen/Exportieren der Ausgabe — menschliche Eingaben können Code, Geheimnisse oder Geschäftstext enthalten. |


### x agent stat pricing

Integrierte Modellpreistabelle ausgeben (CNY/Million Token) für die sitzungsübergreifende Kostenberechnung durch KI-Agenten


- **Beispiele**:

Beispiel: Preistabelle als TSV ausgeben zur Verwendung mit awk oder als Referenz für KI-Agenten

```sh
x agent stat pricing --format tsv
```

Beispiel: Preistabelle als JSON ausgeben

```sh
x agent stat pricing --format json
```

- **Verwendung**:

```sh
x agent stat pricing [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--format` |  | Ausgabeformat |
