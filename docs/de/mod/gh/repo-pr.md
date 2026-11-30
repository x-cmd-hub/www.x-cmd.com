---
url: /de/mod/gh/repo-pr.md
---
# x gh repo pr

Verwaltung der Repo-Pull-Requests

## Beispiele

Pull-Requests von &lt;owner/repo&gt; mit Status offen auflisten

```sh
x gh repo pr ls --repo <owner/repo>
```

PR &lt;pr_number&gt; in &lt;owner/repo&gt; per Squash zusammenführen

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | Pull-Requests auflisten |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | Pull-Request zusammenführen |
| [x gh repo pr create](#x-gh-repo-pr-create) | Pull-Request erstellen |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | Pull-Request bearbeiten |
| [x gh repo pr info](#x-gh-repo-pr-info) | Informationen zum Pull-Request anzeigen |


### x gh repo pr ls

Pull-Requests auflisten


- **Beispiele**:

Pull-Requests mit Status offen auflisten

```sh
x gh repo pr ls --repo <owner/repo>
```

- **Verwendung**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

Pull-Request zusammenführen


- **Beispiele**:

PR &lt;pr_number&gt; in &lt;owner/repo&gt; per Squash zusammenführen

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Verwendung**:

```sh
x gh repo pr merge <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gh repo pr create

Pull-Request erstellen


- **Verwendung**:

```sh
x gh repo pr create
```

### x gh repo pr edit

Pull-Request bearbeiten


- **Verwendung**:

```sh
x gh repo pr edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |


### x gh repo pr info

Informationen zum Pull-Request anzeigen


- **Verwendung**:

```sh
x gh repo pr info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | PR-Nummer |
