---
url: /de/mod/gl/repo-mr.md
---
# x gl repo mr

Verwaltung der Repo-Merge-Requests

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl repo mr ls](#x-gl-repo-mr-ls) | Projekt-Merge-Requests auflisten |
| [x gl repo mr create](#x-gl-repo-mr-create) | Merge-Requests im Projekt erstellen |
| [x gl repo mr edit](#x-gl-repo-mr-edit) | Merge-Requests im Projekt bearbeiten |
| [x gl repo mr merge](#x-gl-repo-mr-merge) | Merge-Requests des Projekts zusammenführen |
| [x gl repo mr rm](#x-gl-repo-mr-rm) | Merge-Requests des Projekts entfernen |
| [x gl repo mr info](#x-gl-repo-mr-info) | Informationen zu den Merge-Requests des Projekts abrufen |


### x gl repo mr ls

Projekt-Merge-Requests auflisten


- **Verwendung**:

```sh
x gl repo mr|pr ls
```

### x gl repo mr create

Merge-Requests im Projekt erstellen


- **Beispiele**:

Im &lt;owner/repo&gt;-Repo einen Merge-Request mit dem Titel &lt;title&gt; vom Branch &lt;source_branch&gt; zum Branch &lt;target_branch&gt; erstellen

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Verwendung**:

```sh
x gl repo mr|pr create
```

### x gl repo mr edit

Merge-Requests im Projekt bearbeiten


- **Beispiele**:

den Titel des Merge-Requests mit der ID 16533 im &lt;owner/repo&gt;-Repo bearbeiten

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Verwendung**:

```sh
x gl repo mr|pr edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Merge-Request-ID |


### x gl repo mr merge

Merge-Requests des Projekts zusammenführen


- **Beispiele**:

den Merge-Request mit der ID 16533 im &lt;owner/repo&gt;-Repo zusammenführen

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Verwendung**:

```sh
x gl repo mr|pr merge <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Merge-Request-ID |


### x gl repo mr rm

Merge-Requests des Projekts entfernen


- **Beispiele**:

den Merge-Request mit der ID 16533 im &lt;owner/repo&gt;-Repo entfernen

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Verwendung**:

```sh
x gl repo mr|pr rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Merge-Request-ID |


### x gl repo mr info

Informationen zu den Merge-Requests des Projekts abrufen


- **Beispiele**:

die Informationen des Merge-Requests mit der ID 16533 im &lt;owner/repo&gt;-Repo abrufen

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Verwendung**:

```sh
x gl repo mr|pr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Merge-Request-ID |
