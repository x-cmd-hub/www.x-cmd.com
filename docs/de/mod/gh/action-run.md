---
url: /de/mod/gh/action-run.md
---
# x gh action run

Laufverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh action run ls](#x-gh-action-run-ls) | Interaktive Benutzeroberfläche zeigt Informationen zu Workflow-Läufen |
| [x gh action run ll](#x-gh-action-run-ll) | Listet Informationen zu Workflow-Läufen eines Repositorys auf. |
| [x gh action run info](#x-gh-action-run-info) | Workflow-Lauf-Informationen abrufen |
| [x gh action run view](#x-gh-action-run-view) | Job-Übersicht für einen Workflow-Lauf auflisten |
| [x gh action run cancel](#x-gh-action-run-cancel) | Bricht einen Workflow-Lauf ab |
| [x gh action run rerun](#x-gh-action-run-rerun) | Einen Workflow-Lauf erneut ausführen |
| [x gh action run browse](#x-gh-action-run-browse) | Workflow-Läufe im Browser öffnen |
| [x gh action run log](#x-gh-action-run-log) | Workflow-Lauf-Protokoll anzeigen |


### x gh action run ls

Interaktive Benutzeroberfläche zeigt Informationen zu Workflow-Läufen


- **Beispiele**:

Interaktive Tabelle mit den Workflows des Repositorys x-cmd/xx

```sh
x gh action run ls -r x-cmd/xx
```

- **Verwendung**:

```sh
x gh action run ls
```

### x gh action run ll

Listet Informationen zu Workflow-Läufen eines Repositorys auf.


- **Beispiele**:

Terminaltabelle mit den Workflows des Repositorys x-cmd/xx

```sh
x gh action run ll -r x-cmd/xx
```

- **Verwendung**:

```sh
x gh action run ll
```

### x gh action run info

Workflow-Lauf-Informationen abrufen


- **Beispiele**:

Workflow-Lauf-Informationen für die Lauf-ID 9458657731 im Repository x-cmd/xx anzeigen

```sh
x gh action run info -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh action run info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh action run view

Job-Übersicht für einen Workflow-Lauf auflisten


- **Beispiele**:

Job-Informationen für den Workflow-Lauf mit ID 9458657731 im Repository x-cmd/xx anzeigen

```sh
x gh action run view -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh action run view|v <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh action run cancel

Bricht einen Workflow-Lauf ab


- **Beispiele**:

Job-Informationen für den Workflow-Lauf mit ID 9458657731 im Repository x-cmd/xx abbrechen

```sh
x gh action run cancel -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh action run cancel <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh action run rerun

Einen Workflow-Lauf erneut ausführen


- **Beispiele**:

Job-Informationen für den Workflow-Lauf mit ID 9458657731 im Repository x-cmd/xx erneut ausführen

```sh
x gh action rerun cancel -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh action run rerun <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh action run browse

Workflow-Läufe im Browser öffnen


- **Beispiele**:

Job-Informationen für den Workflow-Lauf mit ID `9458657731` im Repository `x-cmd/xx` im Web-Browser öffnen.

```sh
x gh action run browse -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh action run browse|b <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |


### x gh action run log

Workflow-Lauf-Protokoll anzeigen


- **Beispiele**:

Laufprotokolle für den Workflow-Lauf mit ID 9458657731 im Repository x-cmd/xx anzeigen.

```sh
x gh action run log -r x-cmd/xx 9458657731
```

- **Verwendung**:

```sh
x gh action run log <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Lauf-ID (über `x gh action run ls` erhältlich) |
