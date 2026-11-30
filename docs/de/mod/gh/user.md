---
url: /de/mod/gh/user.md
---
# x gh user

Benutzerverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | Benutzerinformationen anzeigen |
| [x gh user email](#x-gh-user-email) | E-Mail-Adressen des aktuellen Benutzers auflisten |
| [x gh user issue](#x-gh-user-issue) | Issues des Benutzers auflisten |
| [x gh user repo](#x-gh-user-repo) | Verwaltung der Benutzer-Repositories |
| [x gh user ssh](#x-gh-user-ssh) | Verwaltung der öffentlichen SSH-Schlüssel des Benutzers |
| [x gh user gpg](#x-gh-user-gpg) | Verwaltung der GPG-Schlüssel des Benutzers |


### x gh user info

Benutzerinformationen anzeigen


- **Beispiele**:

Informationen zum aktuellen Benutzer anzeigen

```sh
x gh user info
```

Benutzerinformationen zu &lt;username&gt; anzeigen

```sh
x gh user info <username>
```

- **Verwendung**:

```sh
x gh user info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldename |


### x gh user email

E-Mail-Adressen des aktuellen Benutzers auflisten


- **Verwendung**:

```sh
x gh user email
```

### x gh user issue

Issues des Benutzers auflisten


- **Verwendung**:

```sh
x gh user issue
```

### x gh user repo

Verwaltung der Benutzer-Repositories


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | Interaktive Benutzeroberfläche zum Anzeigen der Repositories des Benutzers |
| [x gh user repo ll](#x-gh-user-repo-ll) | Repositories des Benutzers auflisten |
| [x gh user repo create](#x-gh-user-repo-create) | Repository für den aktuellen Benutzer erstellen |


### x gh user repo ls

Interaktive Benutzeroberfläche zum Anzeigen der Repositories des Benutzers


- **Verwendung**:

```sh
x gh user repo ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldename |


### x gh user repo ll

Repositories des Benutzers auflisten


- **Beispiele**:

Repositories des aktuellen Benutzers auflisten

```sh
x gh user repo ls
```

Repositories des Benutzers &lt;username&gt; auflisten

```sh
x gh user repo ls <username>
```

- **Verwendung**:

```sh
x gh user repo ll <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzer-Anmeldename |


### x gh user repo create

Repository für den aktuellen Benutzer erstellen


- **Verwendung**:

```sh
x gh user repo create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-Name |


### x gh user ssh

Verwaltung der öffentlichen SSH-Schlüssel des Benutzers


- **Beispiele**:

Öffentlichen SSH-Schlüssel des aktuellen Benutzers auflisten

```sh
x gh user ssh ls
```

Öffentlichen Schlüssel über stdin übergeben, um einen öffentlichen SSH-Schlüssel zu erstellen

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | Öffentliche SSH-Schlüssel des Benutzers auflisten |
| [x gh user ssh create](#x-gh-user-ssh-create) | Einen öffentlichen SSH-Schlüssel für den Benutzer erstellen |
| [x gh user ssh info](#x-gh-user-ssh-info) | Informationen zu einem öffentlichen SSH-Schlüssel ausgeben |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | Einen öffentlichen SSH-Schlüssel des Benutzers entfernen |


### x gh user ssh ls

Öffentliche SSH-Schlüssel des Benutzers auflisten


- **Verwendung**:

```sh
x gh user ssh ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzernamen angeben. Standard ist der aktuelle Benutzer |


### x gh user ssh create

Einen öffentlichen SSH-Schlüssel für den Benutzer erstellen


- **Beispiele**:

Einen öffentlichen SSH-Schlüssel erstellen, wobei der Schlüsseltitel &lt;title&gt; ist

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

Öffentlichen Schlüssel über stdin übergeben, um einen öffentlichen SSH-Schlüssel zu erstellen

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Verwendung**:

```sh
x gh user ssh create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der öffentliche SSH-Schlüssel, stdin '-' |


### x gh user ssh info

Informationen zu einem öffentlichen SSH-Schlüssel ausgeben


- **Verwendung**:

```sh
x gh user ssh info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die ID des öffentlichen SSH-Schlüssels (ermittelt mit `x gh user ssh ls`) |


### x gh user ssh rm

Einen öffentlichen SSH-Schlüssel des Benutzers entfernen


- **Verwendung**:

```sh
x gh user ssh rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die ID des öffentlichen SSH-Schlüssels (ermittelt mit `x gh user ssh ls`) |


### x gh user gpg

Verwaltung der GPG-Schlüssel des Benutzers


- **Beispiele**:

GPG-Schlüssel des aktuellen Benutzers auflisten

```sh
x gh user gpg ls
```

Eine GPG-Pipeline über stdin verwenden, um einen GPG-Schlüssel für den aktuellen Benutzer hinzuzufügen

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | GPG-Schlüssel des Benutzers auflisten |
| [x gh user gpg create](#x-gh-user-gpg-create) | Einen GPG-Schlüssel für den Benutzer erstellen |
| [x gh user gpg info](#x-gh-user-gpg-info) | Informationen zu einem GPG-Schlüssel ausgeben |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | Einen GPG-Schlüssel des Benutzers entfernen |


### x gh user gpg ls

GPG-Schlüssel des Benutzers auflisten


- **Verwendung**:

```sh
x gh user gpg ls <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benutzernamen angeben. Standard ist der aktuelle Benutzer |


### x gh user gpg create

Einen GPG-Schlüssel für den Benutzer erstellen



::: tip * Über das Erzeugen eines neuen GPG-Schlüssels:
https://docs.github.com/de/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* ASCII-armored-Format, zum Beispiel: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **Beispiele**:

Einen GPG-Schlüssel für den aktuellen Benutzer hinzufügen

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

Eine GPG-Pipeline über stdin verwenden, um einen GPG-Schlüssel für den aktuellen Benutzer hinzuzufügen

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Verwendung**:

```sh
x gh user gpg create <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ein GPG-Schlüssel im ASCII-Armor-Format. stdin(-) |


### x gh user gpg info

Informationen zu einem GPG-Schlüssel ausgeben


- **Verwendung**:

```sh
x gh user gpg info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die GPG-Schlüssel-ID (ermittelt mit `x gh user gpg ls`) |


### x gh user gpg rm

Einen GPG-Schlüssel des Benutzers entfernen


- **Verwendung**:

```sh
x gh user gpg rm <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die GPG-Schlüssel-ID (ermittelt mit `x gh user gpg ls`) |
