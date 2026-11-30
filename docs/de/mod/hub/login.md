---
url: /de/mod/hub/login.md
---
# x hub login

Anmelden/Konto registrieren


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


## Beispiele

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

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hub login wxqr](#x-hub-login-wxqr) | WeChat-QR-Code-Anmeldung |
| [x hub login wechat](#x-hub-login-wechat) | WeChat-Anmeldung über die Webseite |
| [x hub login github](#x-hub-login-github) | GitHub-Anmeldung über die Webseite |
| [x hub login email](#x-hub-login-email) | E-Mail-Anmeldung (erfordert vorheriges Binden einer E-Mail-Adresse) |
| [x hub login verify](#x-hub-login-verify) | Manuell prüfen, ob die Anmeldung abgeschlossen ist (nach dem Beenden der automatischen Abfrage verwenden) |


### x hub login wxqr

WeChat-QR-Code-Anmeldung


- **Verwendung**:

```sh
x hub login wxqr
```

### x hub login wechat

WeChat-Anmeldung über die Webseite


- **Verwendung**:

```sh
x hub login wechat
```

### x hub login github

GitHub-Anmeldung über die Webseite


- **Verwendung**:

```sh
x hub login github
```

### x hub login email

E-Mail-Anmeldung (erfordert vorheriges Binden einer E-Mail-Adresse)


- **Verwendung**:

```sh
x hub login email
```

### x hub login verify

Manuell prüfen, ob die Anmeldung abgeschlossen ist (nach dem Beenden der automatischen Abfrage verwenden)


- **Verwendung**:

```sh
x hub login verify <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Login-Ticket (optional, standardmäßig das Ticket aus der letzten Abfrage) |
