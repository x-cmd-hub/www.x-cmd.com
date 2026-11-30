---
url: /de/mod/mac/tidsudo.md
---
# x mac tidsudo

TouchID-Unterstützung für die sudo-Authentifizierung verwalten

## Beispiele

TouchID für die sudo-Authentifizierung verwenden und bei Fehlschlag auf die Passwortprüfung zurückfallen

```sh
x mac tidsudo enable
```

Aktuellen TouchID-Authentifizierungsstatus prüfen

```sh
x mac tidsudo status
```

TouchID für die sudo-Authentifizierung deaktivieren und zur reinen Passwortprüfung zurückkehren

```sh
x mac tidsudo disable
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac tidsudo status](#x-mac-tidsudo-status) | Prüfen, ob TouchID für die sudo-Authentifizierung aktiviert ist |
| [x mac tidsudo enable](#x-mac-tidsudo-enable) | TouchID für die sudo-Authentifizierung verwenden und bei Fehlschlag auf die Passwortprüfung zurückfallen |
| [x mac tidsudo disable](#x-mac-tidsudo-disable) | TouchID für die sudo-Authentifizierung deaktivieren und zur reinen Passwortprüfung zurückkehren |


### x mac tidsudo status

Prüfen, ob TouchID für die sudo-Authentifizierung aktiviert ist


- **Verwendung**:

```sh
x mac tidsudo status
```

### x mac tidsudo enable

TouchID für die sudo-Authentifizierung verwenden und bei Fehlschlag auf die Passwortprüfung zurückfallen


- **Verwendung**:

```sh
x mac tidsudo enable
```

### x mac tidsudo disable

TouchID für die sudo-Authentifizierung deaktivieren und zur reinen Passwortprüfung zurückkehren


- **Verwendung**:

```sh
x mac tidsudo disable
```