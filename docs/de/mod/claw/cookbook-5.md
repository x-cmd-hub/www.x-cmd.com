---
url: /de/mod/claw/cookbook-5.md
---

# Telegram mit dem KI-Agenten verbinden

`x telegram` stellt den Zugang zu Telegram-Bots bereit. Mit `x claw` kannst du direkt aus Telegram heraus mit KI-Agenten chatten.

## Telegram-Bot erstellen

1. Füge den Kanal [BotFather](https://t.me/botfather) hinzu

2. Sende den Befehl /newbot und folge den Abfragen, um Namen und Benutzernamen des Bots festzulegen (muss mit "bot" enden).
- Nach der erfolgreichen Erstellung liefert BotFather ein API Token. Kopiere es und speichere es.

![BotFather](/de/image/mod/openclaw.5_1.webp)

## Ersteinrichtung

Token konfigurieren:

```bash
x telegram init
```

## Dienst starten

```bash
x telegram bot service start
```

Der Dienst läuft im Hintergrund.

## Claw starten

```bash
x claw start
```

## Loslegen

Schicke dem Bot in Telegram eine Nachricht. `x claw` empfängt, verarbeitet und beantwortet sie automatisch über Claude Code.
