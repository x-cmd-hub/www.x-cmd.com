---
url: /de/mod/feishu/login.md
---
# x feishu login

Anmeldung, um per QR-Code-Scan einen Feishu-Bot zu erstellen


::: tip Feishu-Bot-Anmeldung (x feishu login)
Anwendungsfall: Erstellen eines intelligenten Feishu-Bots durch Scannen eines QR-Codes mit der Feishu-App

Dieser Befehl ruft app_id und app_secret ab und speichert sie automatisch in der Konfiguration

Nach erfolgreicher Anmeldung können Sie die intelligenten Bot-Funktionen direkt nutzen



Laufzeitumgebung automatisch erkennen:

  Interaktives Terminal - Blockiermodus, wartet auf den QR-Scan und speichert die Konfiguration

  Nicht-Terminal (Agent/Pipe) - Nicht blockierender Modus, gibt sofort QR-Code und Sitzung zurück



Agent-Ablauf:
  1. x feishu login          - QR-Code abrufen
  2. x feishu login --check   - Status prüfen, speichert die Konfiguration nach erfolgreichem Scan
:::


## Beispiele

QR-Code scannen, um sich anzumelden und einen Feishu-Bot zu erstellen

```sh
x feishu login
```

Anmeldestatus prüfen (Agent-Modus)

```sh
x feishu login --check
```

## Verwendung

```sh
x feishu login
```