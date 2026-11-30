---
url: /de/mod/tea/user.md
---
# x tea user

Benutzerverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | Benutzerinformationen anzeigen |
| [x tea user repo](#x-tea-user-repo) | Verwaltung der Benutzer-Repositories |
| [x tea user email](#x-tea-user-email) | E-Mail-Adressen des aktuellen Benutzers auflisten |


### x tea user info

Benutzerinformationen anzeigen


- **Beispiele**:

Aktuelle Benutzerinformationen anzeigen

```sh
x tea user info
```

Informationen zum Benutzer &lt;username&gt; anzeigen

```sh
x tea user info <username>
```

- **Verwendung**:

```sh
x tea user info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Login |


### x tea user repo

Verwaltung der Benutzer-Repositories


- **Beispiele**:

Die Repositories des aktuellen Benutzers über eine interaktive Oberfläche auflisten

```sh
x tea user repo ls
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | Benutzer-Repositories über eine interaktive Oberfläche anzeigen |
| [x tea user repo ll](#x-tea-user-repo-ll) | Benutzer-Repositories auflisten |
| [x tea user repo create](#x-tea-user-repo-create) | Repository des aktuellen Benutzers erstellen |


### x tea user repo ls

Benutzer-Repositories über eine interaktive Oberfläche anzeigen


- **Verwendung**:

```sh
x tea user repo ls
```

### x tea user repo ll

Benutzer-Repositories auflisten


- **Verwendung**:

```sh
x tea user repo ll
```

### x tea user repo create

Repository des aktuellen Benutzers erstellen


- **Verwendung**:

```sh
x tea user repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositorys |


### x tea user email

E-Mail-Adressen des aktuellen Benutzers auflisten


- **Verwendung**:

```sh
x tea user email
```