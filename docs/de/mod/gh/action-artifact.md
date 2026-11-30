---
url: /de/mod/gh/action-artifact.md
---
# x gh action artifact

Artefaktverwaltung

## Beispiele

Artefakte eines Repositorys auflisten

```sh
x gh action artifact ls --repo <owner/repo>
```

Artefakt &lt;artifact_id&gt; aus den Artefakten des Repos &lt;owner/repo&gt; in den lokalen Standardpfad herunterladen

```sh
x gh action artifact download --repo <owner/repo> <artifact_id>
```

Artefakt &lt;artifact_id&gt; aus den Artefakten des Repos &lt;owner/repo&gt; in den lokalen aktuellen Pfad herunterladen

```sh
x gh action artifact download --repo <owner/repo> --output . <artifact_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh action artifact ls](#x-gh-action-artifact-ls) | Interaktive Benutzeroberfläche zeigt Build-Artefakte nach Eigentümer |
| [x gh action artifact ll](#x-gh-action-artifact-ll) | Build-Artefakte eines Repositorys auflisten |
| [x gh action artifact info](#x-gh-action-artifact-info) | Detailinformationen zu Build-Artefakten eines Workflow-Laufs abrufen |
| [x gh action artifact rm](#x-gh-action-artifact-rm) | Ein Artefakt eines Repositorys entfernen |
| [x gh action artifact download](#x-gh-action-artifact-download) | Artefakt aus den Repository-Artefakten herunterladen |


### x gh action artifact ls

Interaktive Benutzeroberfläche zeigt Build-Artefakte nach Eigentümer


- **Beispiele**:

Interaktive Tabelle zur Anzeige von Workflow-Informationen

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Verwendung**:

```sh
x gh action artifact ls
```

### x gh action artifact ll

Build-Artefakte eines Repositorys auflisten


- **Beispiele**:

Terminaltabelle zur Anzeige von Workflow-Informationen

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Verwendung**:

```sh
x gh action artifact ll
```

### x gh action artifact info

Detailinformationen zu Build-Artefakten eines Workflow-Laufs abrufen


- **Beispiele**:

Detailinformationen zu den Build-Artefakten der Workflow-ID 1587823767 im Repository x-cmd/xx abrufen

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Verwendung**:

```sh
x gh action artifact info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Artefakt-ID (über `x gh action artifact ls` ermittelbar) |


### x gh action artifact rm

Ein Artefakt eines Repositorys entfernen


- **Beispiele**:

Die Build-Artefakte der Workflow-ID 1587823767 im Repository x-cmd/xx löschen

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Verwendung**:

```sh
x gh action artifact rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Artefakt-ID (über `x gh action artifact ls` ermittelbar) |


### x gh action artifact download

Artefakt aus den Repository-Artefakten herunterladen


- **Beispiele**:

Die Build-Artefakte des Workflow-Laufs 1587823767 aus dem Repository x-cmd/xx herunterladen

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

Die Build-Artefakte der Workflow-ID 1587823767 aus dem Repository `x-cmd/xx` in das aktuelle Verzeichnis herunterladen

```sh
x gh action artifact download --repo x-cmd/xx --output . 1587823767
```

- **Verwendung**:

```sh
x gh action artifact download|install <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Artefakt-ID (über `x gh action artifact ls` ermittelbar) |
