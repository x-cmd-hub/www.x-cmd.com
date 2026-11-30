---
url: /de/mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

Verbinden Sie Ihre KI (Claude, Kimi, Codex usw.) mit WeChat, Qywx, Feishu und Telegram.

Erwähnen Sie den Bot in einem Gruppenchat, und die KI sucht, programmiert und verarbeitet Daten autonom und sendet die Ergebnisse zurück.

Tippen Sie einfach x claw, um mit dem KI-Administrator zu sprechen — Plattformen verwalten, Chatverlauf durchsuchen und geplante Aufgaben einrichten.


::: tip Tippen Sie x claw, um mit dem KI-Administrator zu sprechen — IM-Plattformen verwalten, Chatverlauf durchsuchen und geplante Aufgaben einrichten.
x claw start startet den Hintergrunddienst; verwenden Sie dann x claw connect &lt;im&gt;, um eine Plattform zu verbinden.

x claw 'msg' für schnelle Abfragen oder einmalige Aufgaben, ohne den interaktiven Modus zu betreten.
:::


## Beispiele

Beispiel: Mit dem KI-Administrator sprechen

```sh
x claw
```

Beispiel: Den Hintergrunddienst claw starten

```sh
x claw start
```

Beispiel: WeChat nach dem Start des Dienstes verbinden

```sh
x claw connect weixin
```

Beispiel: Schnelle Abfrage des Chatverlaufs für eine Zusammenfassung

```sh
x claw '今天飞书群有什么重要消息'
```

Beispiel: Eine Diskussion zusammenfassen und Aufgaben in einem Satz extrahieren

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

Beispiel: Dienst starten und alle Feishu-Gruppen verbinden

```sh
x claw start && x claw connect feishu:groups
```

Beispiel: Status von Dienst, IM-Verbindungen und geplanten Aufgaben prüfen

```sh
x claw status
```

Beispiel: Protokolle des claw-Dienstes ansehen

```sh
x claw log
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claw start](/de/mod/claw/start.md) | Den Hintergrunddienst von x claw starten |
| [x claw stop](/de/mod/claw/stop.md) | Hintergrunddienst von x claw beenden; der Bot empfängt und antwortet nicht mehr |
| [x claw restart](/de/mod/claw/restart.md) | Hintergrunddienst von x claw neu starten und IM-Plattformen neu verbinden |
| [x claw service](/de/mod/claw/service.md) | Den x-claw-Hintergrunddienst verwalten |
| [x claw status](/de/mod/claw/status.md) | Status des Gateway-Dienstes anzeigen |
| [x claw log](/de/mod/claw/log.md) | Protokolle des Gateway-Dienstes anzeigen (nach Zeitleiste sortiert) |
| [x claw connect](/de/mod/claw/connect.md) | Mit IM-Plattform(en) verbinden und den Kanal für die Nachrichtenüberwachung aktivieren. Mehrere Plattformen gleichzeitig werden unterstützt. |
| [x claw disconnect](/de/mod/claw/disconnect.md) | Verbindung zu IM-Plattform(en) trennen und die Nachrichtenüberwachung beenden. Mehrere Plattformen gleichzeitig werden unterstützt. |
| [x claw agentrequest](/de/mod/claw/agentrequest.md) | Eine Nachrichtenanfrage an den KI-Agenten senden, damit er einen Task ausführt und die Antwort in die angegebene IM-Sitzung schickt. |
| [x claw weixin](/de/mod/claw/weixin.md) | Werkzeuge zur Abfrage von WeChat-Nachrichten |
| [x claw telegram](/de/mod/claw/telegram.md) | Werkzeuge zur Abfrage von Telegram-Nachrichten |
| [x claw feishu](/de/mod/claw/feishu.md) | Werkzeuge zur Abfrage von Feishu-Nachrichten |
| [x claw cron](/de/mod/claw/cron.md) | Verwaltung geplanter Aufgaben (Kapselt x cron) |
| [x claw harness](/de/mod/claw/harness.md) | Anzeigen oder Wechseln des von claw verwendeten Standard-Agent-Harness (z. B. claude, codex, kimi-cli). |
| [x claw manager](/de/mod/claw/manager.md) | Standard-Unterbefehl von x claw. Mit dem Kernadministrator sprechen, um IM-Plattformen, Chatverlauf und geplante Aufgaben zu verwalten. |
| [x claw workspace](/de/mod/claw/workspace.md) | Workspace-Vorlagen manuell prüfen und aktualisieren |
| [x claw init](/de/mod/claw/init.md) | Initialisiert die von claw benötigte KI-Agent-Konfiguration (führt intern x agent init aus) |
| [x claw qywx](/de/mod/claw/qywx.md) | Werkzeuge zur Abfrage von Qywx-Nachrichten |
