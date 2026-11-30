---
url: /de/mod/claw/cookbook-2.md
---

# KI-Agent mit Feishu verbinden

Wenn du KI mit Feishu verbindest, stößt du auf ein bekanntes Problem: vorhandene Lösungen (wie openclaw) verlangen oft, dass Nachrichten über die eingebaute Agent-Engine des jeweiligen Angebots verarbeitet werden. Wenn dein Workflow aber stark von lokalen Engines wie Claude Code, Cursor oder Codex abhängt, wird diese erzwungene Bindung zur Einschränkung.

Die von **`x-cmd`** bereitgestellte Werkzeugkette **`x claw`** + **`x feishu`** löst dieses Problem: Du legst selbst fest, wie du Feishu-Nachrichten empfängst und welche KI-Engine (Claude / Codex / Kimi / Gemini) sie verarbeitet — **du hast die volle Kontrolle**.

## Mit Feishu im Privatchat verbinden

Die folgenden Schritte verbinden den KI-Agenten mit dem Feishu-Privatchat und machen aus dem Agenten deinen persönlichen KI-Assistenten — chatte direkt in Feishu mit ihm und lass ihn dich jederzeit unterstützen.

### Schritt 1: Bei Feishu anmelden und Bot konfigurieren

Führe den folgenden Befehl aus und scanne den QR-Code, um dich bei Feishu anzumelden:

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

Nachdem du den QR-Code mit der Feishu-App gescannt hast, wirst du gefragt, wie es weitergehen soll:

- **Bestehenden Bot auswählen**: Wenn du schon einmal einen Feishu-Bot erstellt hast, kannst du ihn direkt auswählen
- **Neuen Bot anlegen**: Wähle diese Option beim ersten Mal, dann legt das System automatisch einen Feishu-Bot an

Nach der erfolgreichen Anmeldung werden die Bot-Zugangsdaten (app_id und app_secret) automatisch gespeichert, und der Bot schickt dir eine Nachricht, damit du die ID des Privatchats bekommst (nötig, um den Privatchat-Überwachungsdienst zu starten).

### Schritt 2: KI-Agent konfigurieren

Führe den interaktiven Konfigurationsbefehl aus und wähle das Agent-Tool, das du verwenden möchtest:

```bash
x agent init
```

- **Bestehende Konfiguration**: Wenn du Claude Code oder Codex schon einmal konfiguriert hast, kannst du es direkt aus der Liste auswählen
- **Ersteinrichtung**: Beim ersten Mal wählst du zum Beispiel "Claude Code + Minimax" einfach über `claude-minimax` in der TUI-Oberfläche aus, die x-cmd startet, gibst deinen API Key ein und drückst Enter — die Konfiguration ist damit schnell erledigt

### Schritt 3: Mit Feishu verbinden

Nachdem du die Konfiguration abgeschlossen hast, startest du den Dienst `claw` mit dem folgenden Befehl, der Feishu-Nachrichten mit deinem gewählten KI-Agenten verbindet:

```bash
x claw start --feishu
```

Nach der erfolgreichen Verbindung kannst du direkt im Feishu-Privatchat-Fenster mit ihm chatten und ihn zu deinem persönlichen Assistenten für die täglichen Aufgaben machen.

## FAQ

### Q: Warum antwortet die KI manchmal langsam?

Das liegt daran, dass x feishu ein **adaptives Polling** einsetzt. Um die API-Limits von Feishu nicht zu reißen und die Ressourcennutzung zu optimieren, passt x feishu das Abfrageintervall je Gruppe dynamisch an die jüngste Aktivität an:

| Gruppenaktivität | Zeit seit der letzten Nachricht | Abfrageintervall |
| --- | --- | --- |
| Aktiv | Innerhalb einer Minute | 2 Sekunden |
| Normal | Innerhalb von 5 Minuten | 10 Sekunden |
| Inaktiv | Über 5 Minuten | 30 Sekunden |
