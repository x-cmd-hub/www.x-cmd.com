---
url: /de/mod/gh/run.md
---
# x gh run

Kurzform für `x gh action run`

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh run ls](#x-gh-run-ls) | Interaktive Benutzeroberfläche zeigt Informationen zu Workflow-Läufen |
| [x gh run ll](#x-gh-run-ll) | Listet Informationen zu Workflow-Läufen eines Repositorys auf. |
| [x gh run info](#x-gh-run-info) | Workflow-Lauf-Informationen abrufen |
| [x gh run view](#x-gh-run-view) | Job-Übersicht für einen Workflow-Lauf auflisten |
| [x gh run cancel](#x-gh-run-cancel) | Bricht einen Workflow-Lauf ab |
| [x gh run rerun](#x-gh-run-rerun) | Einen Workflow-Lauf erneut ausführen |
| [x gh run browse](#x-gh-run-browse) | Workflow-Läufe im Browser öffnen |
| [x gh run log](#x-gh-run-log) | Workflow-Lauf-Protokoll anzeigen |


### x gh run ls

Interaktive Benutzeroberfläche zeigt Informationen zu Workflow-Läufen


- **Beispiele**:

Interaktive Tabelle mit den Workflows des Repositorys x-cmd/xx

```sh
x gh action run ls -r x-cmd/xx
```

- **Verwendung**:

```sh
x gh run ls
```

### x gh run ll

Listet Informationen zu Workflow-Läufen eines Repositorys auf.


- **Beispiele**:

Terminaltabelle mit den Workflows des Repositorys x-cmd/xx

```sh
x gh action run ll -r x-cmd/xx
```

- **Verwendung**:

```sh
x gh run ll
```

### x gh run info

Workflow-Lauf-Informationen abrufen


- **Beispiele**:

Workflow-Lauf-Informationen für die Lauf-ID 9458657731 im Repository x-cmd/xx anzeigen

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh run info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh run view

Job-Übersicht für einen Workflow-Lauf auflisten


- **Beispiele**:

Job-Informationen für den Workflow-Lauf mit ID 9458657731 im Repository x-cmd/xx anzeigen

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh run view|v <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh run cancel

Bricht einen Workflow-Lauf ab


- **Beispiele**:

Job-Informationen für den Workflow-Lauf mit ID 9458657731 im Repository x-cmd/xx abbrechen

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh run cancel <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh run rerun

Einen Workflow-Lauf erneut ausführen


- **Beispiele**:

Job-Informationen für den Workflow-Lauf mit ID 9458657731 im Repository x-cmd/xx erneut ausführen

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh run rerun <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh run browse

Workflow-Läufe im Browser öffnen


- **Beispiele**:

Job-Informationen für den Workflow-Lauf mit ID `9458657731` im Repository `x-cmd/xx` im Web-Browser öffnen.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh run browse|b <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh run log

Workflow-Lauf-Protokoll anzeigen


- **Beispiele**:

Laufprotokolle für den Workflow-Lauf mit ID 9458657731 im Repository x-cmd/xx anzeigen.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh run log <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |
