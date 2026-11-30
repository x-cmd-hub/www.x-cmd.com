---
url: /de/mod/gh/repo-file.md
---
# x gh repo file

Verwaltung der Repo-Mitwirkenden

## Beispiele

Inhalt des Repository-Stammverzeichnisses auflisten

```sh
x gh repo file ls --repo <owner/repo>
```

Inhalt des angegebenen Verzeichnisses &lt;dir&gt; des Repositories auflisten

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

Lokale Datei &lt;base_file_path&gt; in &lt;owner/repo&gt; github-Repository Standardbranch &lt;target_file_path&gt; hochladen

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | Inhalt des Repository-Verzeichnisses auflisten |
| [x gh repo file tree](#x-gh-repo-file-tree) | Baum des Inhalts des Repository-Verzeichnisses anzeigen |
| [x gh repo file upload](#x-gh-repo-file-upload) | Datei in das Repository hochladen |
| [x gh repo file download](#x-gh-repo-file-download) | Datei aus dem Repo herunterladen |


### x gh repo file ls

Inhalt des Repository-Verzeichnisses auflisten



::: tip
Um alle Dateien aufzulisten, können Sie den Befehl `x gh repo file tree` verwenden
:::


- **Verwendung**:

```sh
x gh repo file ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Verzeichnispfad des Repos. Standard ist der Stammpfad |


### x gh repo file tree

Baum des Inhalts des Repository-Verzeichnisses anzeigen



::: tip
Beim Verwenden des rekursiven Parameters ist das Array auf 100.000 Einträge und maximal 7 MB begrenzt.
:::


- **Verwendung**:

```sh
x gh repo file tree <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | SHA des Ziel-Baums. Standard ist der Wurzelpfad des Repos |


### x gh repo file upload

Datei in das Repository hochladen


- **Beispiele**:

Lokale Datei &lt;base_file_path&gt; in &lt;owner/repo&gt; github-Repository Standardbranch &lt;target_file_path&gt; hochladen

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **Verwendung**:

```sh
x gh repo file upload <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zielpfad des hochgeladenen Repos |


### x gh repo file download

Datei aus dem Repo herunterladen


- **Verwendung**:

```sh
x gh repo file download <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zieldateipfad im Repo |
| `#2` | In den angegebenen lokalen Dateipfad herunterladen. (Optional: aktuelles Verzeichnis) |
