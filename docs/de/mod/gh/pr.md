---
url: /de/mod/gh/pr.md
---
# x gh pr

Repository-Pull-Request-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | Pull-Requests auflisten |
| [x gh pr merge](#x-gh-pr-merge) | Pull-Request zusammenführen |
| [x gh pr create](#x-gh-pr-create) | Pull-Request erstellen |
| [x gh pr edit](#x-gh-pr-edit) | Pull-Request bearbeiten |
| [x gh pr info](#x-gh-pr-info) | Informationen zum Pull-Request anzeigen |


### x gh pr ls

Pull-Requests auflisten


- **Beispiele**:

PRs im Status offen des Repositories ollama/ollama auflisten

```sh
x gh pr ls --repo ollama/ollama
```

PRs im Status geschlossen des Repositories ollama/ollama auflisten

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **Verwendung**:

```sh
x gh pr ls
```

### x gh pr merge

Pull-Request zusammenführen


- **Beispiele**:

Den Pull request mit der ID 1 aus dem Repository `x-cmd/x-cmd` per Squash zusammenführen

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **Verwendung**:

```sh
x gh pr merge <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gh pr create

Pull-Request erstellen


- **Beispiele**:

Erstellt einen neuen PR im Repository x-cmd-pkg/x-cmd-pkg mit dem Titel "fix bug", der Beschreibung "fix a bug", ausgehend vom Branch `my_branch` in Richtung `main`.

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **Verwendung**:

```sh
x gh pr create
```

### x gh pr edit

Pull-Request bearbeiten


- **Beispiele**:

Ändert den Titel des Pull-Requests mit der Nummer 1 in "fix bug"

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **Verwendung**:

```sh
x gh pr edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gh pr info

Informationen zum Pull-Request anzeigen


- **Beispiele**:

Den Pull-Request mit der Nummer 1 im Repository ollama/ollama ansehen

```sh
x gh pr info --repo ollama/ollama 1
```

- **Verwendung**:

```sh
x gh pr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |
