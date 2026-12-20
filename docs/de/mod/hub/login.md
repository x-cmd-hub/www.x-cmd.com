---
url: /de/mod/hub/login.md
---
# x hub login

Anmelden/Konto registrieren


::: tip
Nicht blockierende Anmeldung: Die ausgegebene URL dem Benutzer zur Autorisierung geben. TOKEN und lokale Konfiguration sind bereits vorhanden; nach der Autorisierung (bis zu 60s) funktionieren APIs und x hub-Unterbefehle direkt - bis dahin bei 401 token_not_active erneut versuchen.
:::


## Beispiele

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

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub login website](#x-hub-login-website) | Browser öffnen, um sich anzumelden und zu autorisieren |
| [x hub login wxqr](#x-hub-login-wxqr) | WeChat-QR-Code im Terminal, scannen zum Anmelden |
| [x hub login email](#x-hub-login-email) | Anmeldung per E-Mail-Bestätigung (gebundene E-Mail erforderlich) |
| [x hub login agent](#x-hub-login-agent) | Nicht blockierend: gibt URL und TOKEN aus und beendet sich dann mit gespeicherter Konfiguration; folge dem ausgegebenen HINT |


### x hub login website

Browser öffnen, um sich anzumelden und zu autorisieren


- **Verwendung**:

```sh
x hub login website
```

### x hub login wxqr

WeChat-QR-Code im Terminal, scannen zum Anmelden


- **Verwendung**:

```sh
x hub login wxqr
```

### x hub login email

Anmeldung per E-Mail-Bestätigung (gebundene E-Mail erforderlich)


- **Verwendung**:

```sh
x hub login email
```

### x hub login agent

Nicht blockierend: gibt URL und TOKEN aus und beendet sich dann mit gespeicherter Konfiguration; folge dem ausgegebenen HINT


- **Verwendung**:

```sh
x hub login agent
```