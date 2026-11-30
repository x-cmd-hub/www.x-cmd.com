---
url: /de/mod/gl/mr.md
---
# x gl mr

Kurzform für `x gl repo mr`

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl mr ls](#x-gl-mr-ls) | Projekt-Merge-Requests auflisten |
| [x gl mr create](#x-gl-mr-create) | Merge-Requests im Projekt erstellen |
| [x gl mr edit](#x-gl-mr-edit) | Merge-Requests im Projekt bearbeiten |
| [x gl mr merge](#x-gl-mr-merge) | Merge-Requests des Projekts zusammenführen |
| [x gl mr rm](#x-gl-mr-rm) | Merge-Requests des Projekts entfernen |
| [x gl mr info](#x-gl-mr-info) | Informationen zu den Merge-Requests des Projekts abrufen |


### x gl mr ls

Projekt-Merge-Requests auflisten


- **Verwendung**:

```sh
x gl mr ls
```

### x gl mr create

Merge-Requests im Projekt erstellen


- **Beispiele**:

Im &lt;owner/repo&gt;-Repo einen Merge-Request mit dem Titel &lt;title&gt; vom Branch &lt;source_branch&gt; zum Branch &lt;target_branch&gt; erstellen

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **Verwendung**:

```sh
x gl mr create
```

### x gl mr edit

Merge-Requests im Projekt bearbeiten


- **Beispiele**:

den Titel des Merge-Requests mit der ID 16533 im &lt;owner/repo&gt;-Repo bearbeiten

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **Verwendung**:

```sh
x gl mr edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Merge-Request-ID |


### x gl mr merge

Merge-Requests des Projekts zusammenführen


- **Beispiele**:

den Merge-Request mit der ID 16533 im &lt;owner/repo&gt;-Repo zusammenführen

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **Verwendung**:

```sh
x gl mr merge <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Merge-Request-ID |


### x gl mr rm

Merge-Requests des Projekts entfernen


- **Beispiele**:

den Merge-Request mit der ID 16533 im &lt;owner/repo&gt;-Repo entfernen

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **Verwendung**:

```sh
x gl mr rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Merge-Request-ID |


### x gl mr info

Informationen zu den Merge-Requests des Projekts abrufen


- **Beispiele**:

die Informationen des Merge-Requests mit der ID 16533 im &lt;owner/repo&gt;-Repo abrufen

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **Verwendung**:

```sh
x gl mr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Merge-Request-ID |
