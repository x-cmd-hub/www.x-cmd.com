---
url: /de/mod/gl/snippet.md
---
# x gl snippet

Snippet-Verwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl snippet list](#x-gl-snippet-list) | Alle Snippets auflisten |
| [x gl snippet add](#x-gl-snippet-add) | Einen neuen Snippet erstellen |
| [x gl snippet get](#x-gl-snippet-get) | Einen einzelnen Snippet abrufen |
| [x gl snippet file](#x-gl-snippet-file) | Gibt den rohen Dateiinhalt als reinen Text zurück |
| [x gl snippet edit](#x-gl-snippet-edit) | Einen bestehenden Snippet aktualisieren |
| [x gl snippet rm](#x-gl-snippet-rm) | Einen bestehenden Snippet löschen |
| [x gl snippet public](#x-gl-snippet-public) | Alle öffentlichen Snippets auflisten |


### x gl snippet list

Alle Snippets auflisten


- **Verwendung**:

```sh
x gl snippet list|ls
```

### x gl snippet add

Einen neuen Snippet erstellen


- **Verwendung**:

```sh
x gl snippet add
```

### x gl snippet get

Einen einzelnen Snippet abrufen


- **Verwendung**:

```sh
x gl snippet get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | ID des abzurufenden Snippets |


### x gl snippet file

Gibt den rohen Dateiinhalt als reinen Text zurück


- **Verwendung**:

```sh
x gl snippet file|f <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | ID des abzurufenden Snippets |


### x gl snippet edit

Einen bestehenden Snippet aktualisieren


- **Verwendung**:

```sh
x gl snippet edit|ed <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | ID des zu aktualisierenden Snippets |


### x gl snippet rm

Einen bestehenden Snippet löschen


- **Verwendung**:

```sh
x gl snippet rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | ID des zu löschenden Snippets |


### x gl snippet public

Alle öffentlichen Snippets auflisten


- **Verwendung**:

```sh
x gl snippet public|p
```