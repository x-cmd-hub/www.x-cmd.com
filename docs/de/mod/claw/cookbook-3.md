---
url: /de/mod/claw/cookbook-3.md
---

# Mit Feishu-Gruppenchats verbinden

Dieser Leitfaden hilft dir, die Feishu-Gruppenchat-Überwachung schnell einzurichten und zu starten. Folge den Schritten unten, um den Bot mit einer Feishu-Gruppe zu verbinden, und wähle je nach Vorliebe **Privatchat-Befehle** oder **Terminalbefehle**, um die Überwachung zu steuern.

## Voraussetzungen

Bevor du mit der Gruppenchat-Überwachung startest, stelle sicher, dass folgende Anforderungen erfüllt sind:

- **Der Bot ist zum Gruppenchat hinzugefügt**: Füge den Bot zuerst der Feishu-Gruppe hinzu, die du überwachen willst
- **Die App hat die Berechtigung "Alle Nachrichten in der Gruppe empfangen"**: Beantrage die App-Berechtigung `im:message.group_msg` in der [Feishu Developer Console](https://open.feishu.cn/app)

![feishu scope](/de/image/mod/claw.2_2.webp)

Sind die Voraussetzungen erfüllt, kannst du eine der beiden Methoden unten wählen:

## Gruppenchat-Überwachung per Privatchat aktivieren

> 💡 **Voraussetzung für diese Methode**: x claw muss im Hintergrund laufen und mit mindestens einer IM-Plattform verbunden sein — der Privatchat-Kanal ist nicht auf Feishu beschränkt. Du kannst den Befehl im Privatchat von **WeChat / Feishu / Telegram / WeChat Work** senden, um die Feishu-Gruppenüberwachung zu aktivieren. Anleitungen zur Einrichtung: [WeChat](/de/mod/claw/cookbook-1.md) · [Feishu](/de/mod/claw/cookbook-2.md) · [WeChat Work](/de/mod/claw/cookbook-4.md) · [Telegram](/de/mod/claw/cookbook-5.md).

Sende ihm einfach einen Befehl im Privatchat, und es öffnet den Kanal im Hintergrund:

- **Überwachung für eine bestimmte Gruppe aktivieren**: Sag ihm `"Help me enable monitoring for [Dev Tech Group]"`
- **Überwachung für alle Gruppen aktivieren**: Sag ihm `"Enable monitoring for all my Feishu groups"`

## Gruppenchat-Verbindungen über das Terminal verwalten

Wenn du die Kontrolle lieber lokal oder über den Server-Terminal haben willst, gehe diese Schritte durch:

### Schritt 1: Gruppenchats verbinden

Wähle je nach Bedarf den passenden Befehl:

- **Einen bestimmten Gruppenchat verbinden**:

```bash
# 1. Gruppen-ID abrufen (beginnt mit oc_)
x feishu group ls
# 2. ID unten durch die gerade gefundene ersetzen und den Befehl ausführen
x claw connect feishu:oc_xxx
```

- **Alle Gruppenchats verbinden**:

```bash
x claw connect feishu:groups

```

### Schritt 2: Dienst starten oder prüfen

- **Wenn `x claw` noch nicht läuft**, führe aus: `x claw start`
- **Wenn `x claw` schon läuft**: Kein Neustart nötig — geh direkt in die Feishu-Gruppe und teste die Antwort des Bots.

## FAQ

### Q: Warum antwortet die KI manchmal langsam?

Das liegt daran, dass x feishu ein **adaptives Polling** einsetzt. Um die API-Limits von Feishu nicht zu reißen und die Ressourcennutzung zu optimieren, passt x feishu das Abfrageintervall je Gruppe dynamisch an die jüngste Aktivität an:

| Gruppenaktivität | Zeit seit der letzten Nachricht | Abfrageintervall |
| --- | --- | --- |
| Aktiv | Innerhalb einer Minute | 2 Sekunden |
| Normal | Innerhalb von 5 Minuten | 10 Sekunden |
| Inaktiv | Über 5 Minuten | 30 Sekunden |
