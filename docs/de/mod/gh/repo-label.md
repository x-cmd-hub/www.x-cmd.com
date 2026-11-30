---
url: /de/mod/gh/repo-label.md
---
# x gh repo label

Verwaltung der Repo-Issue-Labels

## Beispiele

Alle Labels des Repos x-cmd/x-cmd auflisten

```sh
x gh repo label ls -r x-cmd/x-cmd
```

Ein "enhancement"-Label für x-cmd/x-cmd erstellen

```sh
x gh repo label create -r x-cmd/x-cmd enhancement
```

Das "enhancement"-Label von x-cmd/x-cmd entfernen

```sh
x gh repo label rm --repo user/myrepo enhancement
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo label ls](#x-gh-repo-label-ls) | Alle Labels des Repos auflisten |
| [x gh repo label create](#x-gh-repo-label-create) | Ein Label für das Repo erstellen |
| [x gh repo label edit](#x-gh-repo-label-edit) | Ein Label des Repos aktualisieren |
| [x gh repo label rm](#x-gh-repo-label-rm) | Ein Label des Repos entfernen |


### x gh repo label ls

Alle Labels des Repos auflisten


- **Verwendung**:

```sh
x gh repo label ls
```

### x gh repo label create

Ein Label für das Repo erstellen


- **Verwendung**:

```sh
x gh repo label create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Labels |


### x gh repo label edit

Ein Label des Repos aktualisieren


- **Verwendung**:

```sh
x gh repo label edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Labels |


### x gh repo label rm

Ein Label des Repos entfernen


- **Verwendung**:

```sh
x gh repo label rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Labels |
