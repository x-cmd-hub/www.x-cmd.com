---
url: /de/mod/claw/cookbook-4.md
---

# WeChat Work mit dem KI-Agenten verbinden

`x qywx` stellt den Zugang zu WeChat-Work-Bots bereit. Mit `x claw` kannst du direkt aus WeChat Work heraus mit KI-Agenten chatten.

## WeChat-Work-Bot erstellen

1. Öffne im WxWork-Client "Workbench" - "Intelligenter Roboter", dann "Roboter erstellen" - "Manuelle Erstellung", und wähle zum Erstellen den API-Modus

![Roboter erstellen](/de/image/mod/openclaw.8_1.webp)
![API-Modus zum Erstellen auswählen](/de/image/mod/openclaw.8_2.webp)

2. Wähle die Erstellung im Modus "Lange Verbindung", hole dir die **Bot-ID** und das **Secret** und speichere sie für später auf

![Lange Verbindung wählen und Zugangsdaten holen](/de/image/mod/openclaw.8_3.webp)

## Ersteinrichtung

Zugangsdaten konfigurieren:

```bash
x qywx init
```

## Dienst starten

```bash
x qywx abot service start
```

Der Dienst läuft im Hintergrund.

## Claw starten

```bash
x claw start
```

## Loslegen

Schicke dem Bot in WeChat Work eine Nachricht. `x claw` empfängt, verarbeitet und beantwortet sie automatisch über Claude Code.
