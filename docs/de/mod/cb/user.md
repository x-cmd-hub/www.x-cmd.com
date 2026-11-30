---
url: /de/mod/cb/user.md
---
# x cb user

Benutzerverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | Benutzerinformationen anzeigen |
| [x cb user repo](#x-cb-user-repo) | Verwaltung der Benutzer-Repositories |
| [x cb user email](#x-cb-user-email) | E-Mail-Adressen des aktuellen Benutzers auflisten |


### x cb user info

Benutzerinformationen anzeigen


- **Beispiele**:

Aktuelle Benutzerinformationen anzeigen

```sh
x cb user info
```

Benutzerinformationen zu &lt;username&gt; anzeigen

```sh
x cb user info <username>
```

- **Verwendung**:

```sh
x cb user info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Login |


### x cb user repo

Verwaltung der Benutzer-Repositories


- **Beispiele**:

Die Repositories des aktuellen Benutzers über eine interaktive Oberfläche auflisten

```sh
x cb user repo ls
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | Interaktive Oberfläche zum Anzeigen der Benutzer-Repositories |
| [x cb user repo ll](#x-cb-user-repo-ll) | Benutzer-Repositories auflisten |
| [x cb user repo create](#x-cb-user-repo-create) | Repository für den aktuellen Benutzer erstellen |


### x cb user repo ls

Interaktive Oberfläche zum Anzeigen der Benutzer-Repositories


- **Verwendung**:

```sh
x cb user repo ls
```

### x cb user repo ll

Benutzer-Repositories auflisten


- **Verwendung**:

```sh
x cb user repo ll
```

### x cb user repo create

Repository für den aktuellen Benutzer erstellen


- **Verwendung**:

```sh
x cb user repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositorys |


### x cb user email

E-Mail-Adressen des aktuellen Benutzers auflisten


- **Verwendung**:

```sh
x cb user email
```