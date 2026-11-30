---
url: /de/mod/fjo/user.md
---
# x fjo user

Benutzerverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | Benutzerinformationen anzeigen |
| [x fjo user repo](#x-fjo-user-repo) | Verwaltung der Benutzer-Repositories |
| [x fjo user email](#x-fjo-user-email) | E-Mail-Adressen des aktuellen Benutzers auflisten |


### x fjo user info

Benutzerinformationen anzeigen


- **Beispiele**:

Informationen zum aktuellen Benutzer anzeigen

```sh
x fjo user info
```

Benutzerinformationen zu &lt;username&gt; anzeigen

```sh
x fjo user info <username>
```

- **Verwendung**:

```sh
x fjo user info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Login |


### x fjo user repo

Verwaltung der Benutzer-Repositories


- **Beispiele**:

Die Repositories des aktuellen Benutzers über eine interaktive UI auflisten

```sh
x fjo user repo ls
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | Interaktive UI zeigt die Repositories des Benutzers |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | Benutzer-Repositories auflisten |
| [x fjo user repo create](#x-fjo-user-repo-create) | Repository für den aktuellen Benutzer erstellen |


### x fjo user repo ls

Interaktive UI zeigt die Repositories des Benutzers


- **Verwendung**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

Benutzer-Repositories auflisten


- **Verwendung**:

```sh
x fjo user repo ll
```

### x fjo user repo create

Repository für den aktuellen Benutzer erstellen


- **Verwendung**:

```sh
x fjo user repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Name des Repositorys |


### x fjo user email

E-Mail-Adressen des aktuellen Benutzers auflisten


- **Verwendung**:

```sh
x fjo user email
```