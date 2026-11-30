---
url: /de/mod/cd/--history.md
---
# x cd --history

Verlaufsverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cd --history ls](#x-cd-history-ls) | Alle Verlaufspfade auflisten |
| [x cd --history top](#x-cd-history-top) | Den angegebenen Pfad an den Anfang des Verlaufs hinzufügen |
| [x cd --history rm](#x-cd-history-rm) | Den angegebenen Pfad aus dem Verlauf löschen |
| [x cd --history head](#x-cd-history-head) | Die ersten Zeilen des Verlaufs auf stdout ausgeben |
| [x cd --history clear](#x-cd-history-clear) | Verlauf leeren |
| [x cd --history trim](#x-cd-history-trim) | Verlauf bereinigen und ungültige Pfadeinträge entfernen |
| [x cd --history which](#x-cd-history-which) | Aktuellen Speicherort der Verlaufsdatei ermitteln |


### x cd --history ls

Alle Verlaufspfade auflisten


- **Verwendung**:

```sh
x cd --history ls
```

### x cd --history top

Den angegebenen Pfad an den Anfang des Verlaufs hinzufügen


- **Verwendung**:

```sh
x cd --history top <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verzeichnispfad |


### x cd --history rm

Den angegebenen Pfad aus dem Verlauf löschen


- **Verwendung**:

```sh
x cd --history rm <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Verzeichnispfad |


### x cd --history head

Die ersten Zeilen des Verlaufs auf stdout ausgeben


- **Verwendung**:

```sh
x cd --history head <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zeilen |


### x cd --history clear

Verlauf leeren


- **Verwendung**:

```sh
x cd --history clear
```

### x cd --history trim

Verlauf bereinigen und ungültige Pfadeinträge entfernen


- **Verwendung**:

```sh
x cd --history trim
```

### x cd --history which

Aktuellen Speicherort der Verlaufsdatei ermitteln


- **Verwendung**:

```sh
x cd --history which
```