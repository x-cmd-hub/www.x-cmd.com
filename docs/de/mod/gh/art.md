---
url: /de/mod/gh/art.md
---
# x gh art

Kurzform für `x gh action artifact`

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh art ls](#x-gh-art-ls) | Interaktive Benutzeroberfläche zeigt Build-Artefakte nach Eigentümer |
| [x gh art ll](#x-gh-art-ll) | Build-Artefakte eines Repositorys auflisten |
| [x gh art info](#x-gh-art-info) | Detailinformationen zu Build-Artefakten eines Workflow-Laufs abrufen |
| [x gh art rm](#x-gh-art-rm) | Ein Artefakt eines Repositorys entfernen |
| [x gh art download](#x-gh-art-download) | Artefakt aus den Repository-Artefakten herunterladen |


### x gh art ls

Interaktive Benutzeroberfläche zeigt Build-Artefakte nach Eigentümer


- **Beispiele**:

Interaktive Tabelle zur Anzeige von Workflow-Informationen

```sh
x gh action artifact ls -r x-cmd/xx
```

- **Verwendung**:

```sh
x gh art ls
```

### x gh art ll

Build-Artefakte eines Repositorys auflisten


- **Beispiele**:

Terminaltabelle zur Anzeige von Workflow-Informationen

```sh
x gh action artifact ll -r x-cmd/xx
```

- **Verwendung**:

```sh
x gh art ll
```

### x gh art info

Detailinformationen zu Build-Artefakten eines Workflow-Laufs abrufen


- **Beispiele**:

Detailinformationen zu den Build-Artefakten der Workflow-ID 1587823767 im Repository x-cmd/xx abrufen

```sh
x gh action artifact info -r x-cmd/xx 1587823767
```

- **Verwendung**:

```sh
x gh art info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Artefakt-ID (über `x gh action artifact ls` ermittelbar) |


### x gh art rm

Ein Artefakt eines Repositorys entfernen


- **Beispiele**:

Die Build-Artefakte der Workflow-ID 1587823767 im Repository x-cmd/xx löschen

```sh
x gh action artifact rm --yes -r x-cmd/xx 1587823767
```

- **Verwendung**:

```sh
x gh art rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Artefakt-ID (über `x gh action artifact ls` ermittelbar) |


### x gh art download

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
x gh art download|install <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Artefakt-ID (über `x gh action artifact ls` ermittelbar) |
