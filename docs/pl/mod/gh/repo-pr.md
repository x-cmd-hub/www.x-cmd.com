---
url: /pl/mod/gh/repo-pr.md
---
# x gh repo pr

zarządzanie pull requestami repozytorium

## Przykłady

wypisz PR repozytorium &lt;owner/repo&gt; o stanie otwartym

```sh
x gh repo pr ls --repo <owner/repo>
```

Scal PR &lt;pr_number&gt; w &lt;owner/repo&gt; metodą squash

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | wypisz pull requesty |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | scal pull request |
| [x gh repo pr create](#x-gh-repo-pr-create) | utwórz pull request |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | edytuj pull request |
| [x gh repo pr info](#x-gh-repo-pr-info) | pokaż informacje o pull request |


### x gh repo pr ls

wypisz pull requesty


- **Przykłady**:

wypisz pull requesty o stanie otwartym

```sh
x gh repo pr ls --repo <owner/repo>
```

- **Użycie**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

scal pull request


- **Przykłady**:

Scal PR &lt;pr_number&gt; w &lt;owner/repo&gt; metodą squash

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Użycie**:

```sh
x gh repo pr merge <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x gh repo pr create

utwórz pull request


- **Użycie**:

```sh
x gh repo pr create
```

### x gh repo pr edit

edytuj pull request


- **Użycie**:

```sh
x gh repo pr edit|ed <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |


### x gh repo pr info

pokaż informacje o pull request


- **Użycie**:

```sh
x gh repo pr info <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | numer PR |
