---
url: /de/mod/gh/repo-topic.md
---
# x gh repo topic

Verwaltung der Repo-Themen

## Beispiele

Alle Repo-Themen von x-cmd/x-cmd auflisten

```sh
x gh repo topic add -r user/x-cmd bug
```

Fügt dem Repo x-cmd ein Thema namens bug hinzu

```sh
x gh repo topic ls -r x-cmd/x-cmd
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh repo topic ls](#x-gh-repo-topic-ls) | Alle Repo-Themen auflisten |
| [x gh repo topic add](#x-gh-repo-topic-add) | Repo-Themen hinzufügen |
| [x gh repo topic replace](#x-gh-repo-topic-replace) | Alle Repo-Themen ersetzen |


### x gh repo topic ls

Alle Repo-Themen auflisten


- **Verwendung**:

```sh
x gh repo topic ls
```

### x gh repo topic add

Repo-Themen hinzufügen


- **Verwendung**:

```sh
x gh repo topic add <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Themen, die dem Repository hinzugefügt werden sollen (durch , getrennt) |


### x gh repo topic replace

Alle Repo-Themen ersetzen


- **Verwendung**:

```sh
x gh repo topic replace <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Themen, die im Repository ersetzt werden sollen (durch , getrennt) |
