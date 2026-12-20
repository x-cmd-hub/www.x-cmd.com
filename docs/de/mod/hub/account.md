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



::: tip
Nicht blockierende Anmeldung: Die ausgegebene URL dem Benutzer zur Autorisierung geben. TOKEN und lokale Konfiguration sind bereits vorhanden; nach der Autorisierung (bis zu 60s) funktionieren APIs und x hub-Unterbefehle direkt - bis dahin bei 401 token_not_active erneut versuchen.
:::


- **Beispiele**:

Konto anmelden/registrieren (einheitliche Authentifizierung), KI-Agenten können dies direkt ausführen

```sh
x hub login
```

Browser zur Anmeldeautorisierung öffnen (GitHub/WeChat/E-Mail im Browser verfügbar)

```sh
x hub login website
```

WeChat-QR-Login direkt im Terminal (Authentifizierung durch den Eigentümer, ohne Zustimmungsseite)

```sh
x hub login wxqr
```

Direkte Anmeldung per E-Mail-Bestätigung (Authentifizierung durch den Eigentümer, ohne Zustimmungsseite)

```sh
x hub login email <email>
```

Nicht blockierende Anmeldung: gibt URL und TOKEN aus, Konfiguration gespeichert, kehrt sofort zurück

```sh
x hub login agent
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x hub account login website](#x-hub-account-login-website) | Browser öffnen, um sich anzumelden und zu autorisieren |
| [x hub account login wxqr](#x-hub-account-login-wxqr) | WeChat-QR-Code im Terminal, scannen zum Anmelden |
| [x hub account login email](#x-hub-account-login-email) | Anmeldung per E-Mail-Bestätigung (gebundene E-Mail erforderlich) |
| [x hub account login agent](#x-hub-account-login-agent) | Nicht blockierend: gibt URL und TOKEN aus und beendet sich dann mit gespeicherter Konfiguration; folge dem ausgegebenen HINT |


### x hub account login website

Browser öffnen, um sich anzumelden und zu autorisieren


- **Verwendung**:

```sh
x hub account login website
```

### x hub account login wxqr

WeChat-QR-Code im Terminal, scannen zum Anmelden


- **Verwendung**:

```sh
x hub account login wxqr
```

### x hub account login email

Anmeldung per E-Mail-Bestätigung (gebundene E-Mail erforderlich)


- **Verwendung**:

```sh
x hub account login email
```

### x hub account login agent

Nicht blockierend: gibt URL und TOKEN aus und beendet sich dann mit gespeicherter Konfiguration; folge dem ausgegebenen HINT


- **Verwendung**:

```sh
x hub account login agent
```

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