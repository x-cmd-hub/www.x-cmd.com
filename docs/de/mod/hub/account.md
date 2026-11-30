---
url: /de/mod/hub/account.md
---
# x hub account

Kontoverwaltung — Informationen anzeigen, umbenennen, binden, Tarif hochstufen

## Beispiele

Kontoinformationen anzeigen (Name, Region, E-Mail, Tarif, Speichernutzung)

```sh
x hub account info
```

Konto anmelden/registrieren

```sh
x hub account login
```

Mit E-Mail anmelden

```sh
x hub account login email <email>
```

Konto umbenennen

```sh
x hub account rename <new_name>
```

E-Mail binden

```sh
x hub account bind email <email>
```

Kontotarif hochstufen

```sh
x hub account upgrade --plan <plan>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub account login](#x-hub-account-login) | Konto anmelden/registrieren, automatisch registrieren, falls es nicht existiert |
| [x hub account logout](#x-hub-account-logout) | Konto abmelden, lokale Token und Schlüssel löschen |
| [x hub account info](#x-hub-account-info) | Kontoinformationen anzeigen (Name, Region, E-Mail, Tarif) und Cloud-Speichernutzung |
| [x hub account rename](#x-hub-account-rename) | Konto umbenennen |
| [x hub account upgrade](#x-hub-account-upgrade) | Kontotarif hochstufen (starter / pro, monatlich oder jährlich) |
| [x hub account bind](#x-hub-account-bind) | E-Mail binden, ermöglicht danach die Anmeldung per E-Mail |
| [x hub account delete](#x-hub-account-delete) | Konto löschen (nicht widerrufbar) |


### x hub account login

Konto anmelden/registrieren, automatisch registrieren, falls es nicht existiert



::: tip Anmeldeablauf für KI-Agenten:
1. `x hub login` ausführen
2. Die URL=xxx aus der Ausgabe lesen
3. Die URL an den Benutzer senden und ihn bitten, sie im Browser zu öffnen und die Autorisierung abzuschließen (eine Bestätigung des Benutzers ist nicht nötig, das Programm fragt automatisch ab)
4. Warten, bis in der Ausgabe STATUS=success erscheint, was bedeutet, dass die Anmeldung erfolgreich war

Wenn die Abfrage timeoutet oder unterbrochen wird (STATUS=timeout), nach Abschluss der Autorisierung

`x hub login verify` ausführen, um erneut zu prüfen:

STATUS=success bedeutet, dass die Anmeldung erfolgreich war, STATUS=pending bedeutet, dass die

Autorisierung im Browser noch nicht abgeschlossen wurde.
:::


- **Beispiele**:

Konto anmelden/registrieren, KI-Agenten können dies direkt ausführen

```sh
x hub login
```

Mit GitHub anmelden

```sh
x hub login github
```

Mit E-Mail anmelden

```sh
x hub login email <email>
```

Mit WeChat anmelden, Ablaufzeit festlegen (z. B. 1d, 7d)

```sh
x hub login --expire <duration> wechat
```

E-Mail-Anmeldung mit benutzerdefiniertem Ablauf und Region

```sh
x hub login --expire <duration> --region <region> email <email>
```

Manuell prüfen, ob die Anmeldung abgeschlossen ist (erneut prüfen, nachdem die automatische Abfrage beendet wurde)

```sh
x hub login verify
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | WeChat-QR-Code-Anmeldung |
| [x hub account login wechat](#x-hub-account-login-wechat) | WeChat-Anmeldung über die Webseite |
| [x hub account login github](#x-hub-account-login-github) | GitHub-Anmeldung über die Webseite |
| [x hub account login email](#x-hub-account-login-email) | E-Mail-Anmeldung (erfordert vorheriges Binden einer E-Mail-Adresse) |
| [x hub account login verify](#x-hub-account-login-verify) | Manuell prüfen, ob die Anmeldung abgeschlossen ist (nach dem Beenden der automatischen Abfrage verwenden) |


### x hub account login wxqr

WeChat-QR-Code-Anmeldung


- **Verwendung**:

```sh
x hub account login wxqr
```

### x hub account login wechat

WeChat-Anmeldung über die Webseite


- **Verwendung**:

```sh
x hub account login wechat
```

### x hub account login github

GitHub-Anmeldung über die Webseite


- **Verwendung**:

```sh
x hub account login github
```

### x hub account login email

E-Mail-Anmeldung (erfordert vorheriges Binden einer E-Mail-Adresse)


- **Verwendung**:

```sh
x hub account login email
```

### x hub account login verify

Manuell prüfen, ob die Anmeldung abgeschlossen ist (nach dem Beenden der automatischen Abfrage verwenden)


- **Verwendung**:

```sh
x hub account login verify <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Login-Ticket (optional, standardmäßig das Ticket aus der letzten Abfrage) |


### x hub account logout

Konto abmelden, lokale Token und Schlüssel löschen


- **Verwendung**:

```sh
x hub account logout
```

### x hub account info

Kontoinformationen anzeigen (Name, Region, E-Mail, Tarif) und Cloud-Speichernutzung


- **Verwendung**:

```sh
x hub account info
```

### x hub account rename

Konto umbenennen


- **Verwendung**:

```sh
x hub account rename <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Neuer Kontoname [regex: ^[a-zA-Z0-9_]{6,16}$] |


### x hub account upgrade

Kontotarif hochstufen (starter / pro, monatlich oder jährlich)


- **Verwendung**:

```sh
x hub account upgrade
```

### x hub account bind

E-Mail binden, ermöglicht danach die Anmeldung per E-Mail


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x hub account bind email](#x-hub-account-bind-email) | E-Mail binden |


### x hub account bind email

E-Mail binden


- **Verwendung**:

```sh
x hub account bind email <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | E-Mail-Adresse |


### x hub account delete

Konto löschen (nicht widerrufbar)


- **Verwendung**:

```sh
x hub account delete
```