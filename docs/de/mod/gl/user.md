---
url: /de/mod/gl/user.md
---
# x gl user

Benutzerverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | Benutzerinformationen anzeigen |
| [x gl user email](#x-gl-user-email) | E-Mail-Adresse des aktuellen Benutzers abrufen |
| [x gl user ssh](#x-gl-user-ssh) | SSH-Schlüssel des Benutzers verwalten |
| [x gl user gpg](#x-gl-user-gpg) | GPG-Schlüssel des Benutzers verwalten |
| [x gl user repo](#x-gl-user-repo) | Repository-Verwaltung des Benutzers |


### x gl user info

Benutzerinformationen anzeigen


- **Verwendung**:

```sh
x gl user info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; oder .id=&lt;user_id&gt; (leer bedeutet aktueller Benutzer) |


### x gl user email

E-Mail-Adresse des aktuellen Benutzers abrufen


- **Verwendung**:

```sh
x gl user email
```

### x gl user ssh

SSH-Schlüssel des Benutzers verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | Öffentliche SSH-Schlüssel des Benutzers auflisten |
| [x gl user ssh info](#x-gl-user-ssh-info) | Informationen zu einem öffentlichen SSH-Schlüssel ausgeben |
| [x gl user ssh create](#x-gl-user-ssh-create) | Öffentlichen SSH-Schlüssel für den Benutzer erstellen |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | Öffentlichen SSH-Schlüssel des Benutzers entfernen |


### x gl user ssh ls

Öffentliche SSH-Schlüssel des Benutzers auflisten


- **Verwendung**:

```sh
x gl user ssh ls
```

### x gl user ssh info

Informationen zu einem öffentlichen SSH-Schlüssel ausgeben


- **Verwendung**:

```sh
x gl user ssh info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | SSH-Schlüssel-ID |


### x gl user ssh create

Öffentlichen SSH-Schlüssel für den Benutzer erstellen


- **Verwendung**:

```sh
x gl user ssh create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der öffentliche SSH-Schlüssel. stdin ("-") |


### x gl user ssh rm

Öffentlichen SSH-Schlüssel des Benutzers entfernen


- **Verwendung**:

```sh
x gl user ssh rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | SSH-Schlüssel-ID |


### x gl user gpg

GPG-Schlüssel des Benutzers verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | GPG-Schlüssel des Benutzers auflisten |
| [x gl user gpg info](#x-gl-user-gpg-info) | Informationen zu einem GPG-Schlüssel ausgeben |
| [x gl user gpg create](#x-gl-user-gpg-create) | GPG-Schlüssel für den Benutzer erstellen |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | GPG-Schlüssel des Benutzers entfernen |


### x gl user gpg ls

GPG-Schlüssel des Benutzers auflisten


- **Verwendung**:

```sh
x gl user gpg ls
```

### x gl user gpg info

Informationen zu einem GPG-Schlüssel ausgeben


- **Verwendung**:

```sh
x gl user gpg info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | GPG-Schlüssel-ID |


### x gl user gpg create

GPG-Schlüssel für den Benutzer erstellen


- **Verwendung**:

```sh
x gl user gpg create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der GPG-Schlüssel. stdin ("-") |


### x gl user gpg rm

GPG-Schlüssel des Benutzers entfernen


- **Verwendung**:

```sh
x gl user gpg rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | GPG-Schlüssel-ID |


### x gl user repo

Repository-Verwaltung des Benutzers


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | Repository des Benutzers auflisten |


### x gl user repo ls

Repository des Benutzers auflisten


- **Verwendung**:

```sh
x gl user repo ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzerpfad (Standard ist der authentifizierte Benutzer) |
