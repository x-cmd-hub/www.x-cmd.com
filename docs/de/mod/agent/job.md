---
url: /de/mod/agent/job.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> job

Langfristige iterative Aufgaben verwalten (erstellen, ausführen, überwachen, stoppen)


::: tip Ablauf des Job-Workflows:
1. run erstellt die Aufgabe, die KI erzeugt automatisch einen Ausführungsplan und iteriert
2. In jeder Iteration führt die KI eine Teilaufgabe aus und aktualisiert den Fortschritt
3. Stoppt, wenn alle Teilaufgaben abgeschlossen sind oder max-iterations erreicht ist, und erzeugt DONE.md
4. Verwenden Sie status jederzeit zur Fortschrittsanzeige, stop zur erzwungenen Beendigung



init, iter und exec sind interne Implementierungen. Benutzer erstellen Aufgaben über run.
:::

::: tip Tipps zur Verwendung der Job-ID:
- Benutzerdefinierte ID: `x agent run --job-id fix-bug-123 "Fix login"`
- Verfolgung über mehrere Befehle: `run --job-id mytask` → `status --job-id mytask` → `stop --job-id mytask`
- Standard-ID: Zeitstempelformat, z. B. 260527_193035
:::

::: tip Ausgabeformate:
- Standard (tty): Interaktive Tabelle mit auswählbaren Aktionen
- --tsv: Tabulator-getrennt, gut für CLI-Filterung `x agent job ls --active | grep error`
- --yml: YAML-strukturiert, gut für KI-Analyse und Skripte
- --csv: Komma-getrennt, kompatibel mit Excel
:::


## Beispiele

Beispiel: Aufgabe erstellen und ausführen, automatisch iterieren bis zum Abschluss

```sh
x agent run "Refactor authentication module"
```

Beispiel: Job-ID + Iterationslimit angeben, leicht zu verfolgen

```sh
x agent run --job-id auth-fix --max-iterations 50 "Fix OAuth"
```

Beispiel: Aktive Aufgaben als YAML-Liste (KI-auswertbar)

```sh
x agent job ls --yml --active
```

Beispiel: Vollständigen Aufgabenstatus anzeigen (YAML mit Dateiliste und Laufzustand)

```sh
x agent job status --job-id auth-fix --yml
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x agent job ls](#x-agent-job-ls) | Alle Aufgaben mit mehreren Formaten und Filtern auflisten |
| [x agent job status](#x-agent-job-status) | Detaillierten Status einer einzelnen Aufgabe anzeigen (Fortschritt, Iterationen, Dateien, Laufzustand).

Farbliche Hervorhebung im tty, reine strukturierte Daten mit --yml. |
| [x agent job run](#x-agent-job-run) | Aufgabe mit vordefinierter Agent-Konfiguration ausführen, Prompt automatisch erstellen und ausführen. |
| [x agent job stop](#x-agent-job-stop) | Hintergrundprozess der angegebenen Aufgabe stoppen (Aufgabenstatus bleibt erhalten) |
| [x agent job retry](#x-agent-job-retry) | Eine vorhandene Aufgabe erneut ausführen, Beschreibung/Konfiguration beibehalten, alten Ausführungsstatus löschen |
| [x agent job rm](#x-agent-job-rm) | Das angegebene Aufgabenverzeichnis löschen (laufende Aufgaben müssen zuerst gestoppt werden) |


### x agent job ls

Alle Aufgaben mit mehreren Formaten und Filtern auflisten


- **Beispiele**:

Beispiel: Interaktive Auswahl im Terminal, sonst TSV

```sh
x agent job ls
```

Beispiel: YAML-Liste aktiver Aufgaben (KI-lesbar)

```sh
x agent job ls --active --yml
```

Beispiel: CSV-Export abgeschlossener Aufgaben

```sh
x agent job ls --completed --csv > done.csv
```

Beispiel: YAML-Liste fehlgeschlagener Aufgaben

```sh
x agent job ls --failed --yml
```

Beispiel: Aufgaben in benutzerdefiniertem Verzeichnis anzeigen

```sh
x agent job ls --job-dir ~/custom-jobs
```

- **Verwendung**:

```sh
x agent job ls [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--job-dir` |  | Übergeordnetes Verzeichnis für Aufgaben angeben (Standard ~/.x-cmd/data/agent/job/) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--active` | Nur aktive Aufgaben anzeigen (PLAN.md vorhanden, aber keine DONE.md) |
| `--completed` | Nur abgeschlossene Aufgaben anzeigen (mit DONE.md) |
| `--failed` | Nur fehlgeschlagene Aufgaben anzeigen (ERROR.md vorhanden oder Exit-Code ungleich 0) |
| `--csv` | CSV-Format (geeignet für den Excel-Import) |
| `--tsv` | TSV-Format (Standard für Nicht-TTY, gut für Pipelines) |
| `--yml` | YAML-Format (strukturiert, gut für KI-Analyse und Skripte) |
| `--app` | Interaktiver App-Modus (Standard im tty, anklickbares Anzeigen/Löschen) |


### x agent job status

Detaillierten Status einer einzelnen Aufgabe anzeigen (Fortschritt, Iterationen, Dateien, Laufzustand).

Farbliche Hervorhebung im tty, reine strukturierte Daten mit --yml.



::: tip Erläuterung der status-Ausgabefelder:
- job/jobdir: Aufgaben-ID und vollständiger Verzeichnispfad
- status: Aufgabenstatus (active/completed/failed/interrupted/unknown)
- running: Ob der Hintergrundprozess läuft (über worker isalive)
- progress: Fertigstellungsprozentsatz und TODO-Fortschritt
- iteration: Aktuelle / maximale Iterationen
- ai: KI-Status, Arbeitstyp, Exit-Signal, Empfehlung
- stats: Geänderte Dateien, Teststatus, Anzahl der Antworten
- time: Zeitstempel für Erstellung und Aktualisierung
- core_files: Liste der Kerndateien (AGENTS.md, PLAN.md, DONE.md, SUMMARY.md, ERROR.md usw.)
- response_files: Liste der Antwortdateien vergangener Iterationen

--yml stabile Felder: job_id, job_dir, status, exit_code, done, error_type, error_summary, summary_file, done_file, error_file, iter, max_iterations, progress, started_at, updated_at, completed_at, description status-Werte: COMPLETE &#124; FAILED &#124; RUNNING &#124; INTERRUPTED &#124; PENDING
:::


- **Beispiele**:

Beispiel: Status der neuesten Aufgabe anzeigen (farbig)

```sh
x agent job status
```

Beispiel: Angegebene Job-ID, YAML-Ausgabe (KI-auswertbar)

```sh
x agent job status --job-id mytask --yml
```

Beispiel: Über Verzeichnispfad anzeigen

```sh
x agent job status --job-dir ~/.x-cmd/data/agent/job/260527_193035
```

Beispiel: Status abrufen und per KI zusammenfassen

```sh
x agent job status --yml | x agent request --pipe "Summarize this task"
```

Beispiel: LLM-optimiertes Format mit Leseanleitung und DONE.md-Inhalt

```sh
x agent job status --llms
```

- **Verwendung**:

```sh
x agent job status [OPTIONS] [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Aufgabenverzeichnispfad (Positionsargument, Alternative zu --job-dir) |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--job-dir` |  | Verzeichnispfad der Aufgabe angeben |
| `--job-id` |  | Aufgaben-ID angeben (am praktischsten, kein vollständiger Pfad nötig) |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--yml` | Reine YAML-Ausgabe erzwingen (keine Farben, strukturiert, KI-freundlich) |
| `--llms` | LLM-optimierte Ausgabe (Leseanleitung + YAML-Daten + automatisch eingebetteter DONE.md-Inhalt) |


### x agent job run

Aufgabe mit vordefinierter Agent-Konfiguration ausführen, Prompt automatisch erstellen und ausführen.



::: tip Abkürzungsalias: `x agent run` ist gleichwertig mit `x agent job run`
Die vollständigen Parameter und Beispiele finden Sie in `x agent run --help`
:::


- **Verwendung**:

```sh
x agent job run
```

### x agent job stop

Hintergrundprozess der angegebenen Aufgabe stoppen (Aufgabenstatus bleibt erhalten)


- **Beispiele**:

Beispiel: Angegebene Aufgabe stoppen

```sh
x agent job stop --job-id job-260527_193035
```

Beispiel: Erste laufende Aufgabe stoppen

```sh
x agent job stop --job-id $(x agent ps | head -1)
```

- **Verwendung**:

```sh
x agent job stop [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--job-id` |  | Zu stoppende Aufgaben-ID |


### x agent job retry

Eine vorhandene Aufgabe erneut ausführen, Beschreibung/Konfiguration beibehalten, alten Ausführungsstatus löschen


- **Beispiele**:

Beispiel: Vorhandene Aufgabe my-task erneut ausführen

```sh
x agent job retry --job-id my-task
```

Beispiel: Erneut ausführen und den vorhandenen Plan beibehalten

```sh
x agent job retry --job-id my-task --keep-plan
```

- **Verwendung**:

```sh
x agent job retry [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--job-id` |  | Erneut auszuführende Aufgaben-ID (muss bereits vorhanden sein) |
| `--job-dir` |  | Übergeordnetes Verzeichnis für Aufgaben angeben |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--keep-plan` | Vorhandene PLAN.md beibehalten, nicht neu generieren |
| `--max-iterations` | Maximale Iterationen für die erneute Ausführung |
| `--harness` | KI-Harness angeben |


### x agent job rm

Das angegebene Aufgabenverzeichnis löschen (laufende Aufgaben müssen zuerst gestoppt werden)


- **Beispiele**:

Beispiel: Aufgabe my-task löschen

```sh
x agent job rm --job-id my-task
```

- **Verwendung**:

```sh
x agent job rm [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--job-id` |  | Zu löschende Aufgaben-ID |
| `--job-dir` |  | Übergeordnetes Verzeichnis für Aufgaben angeben |
