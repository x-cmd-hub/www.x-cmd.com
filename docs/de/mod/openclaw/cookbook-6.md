---
url: /de/mod/openclaw/cookbook-6.md
---

# Feishu-Bot konfigurieren

::: danger ⚠️ Sicherheitswarnung
OpenClaw (früher Clawdbot) und seine Agent-bezogenen Funktionen können gewisse Risiken bergen.<br>
Damit Agents nicht außer Kontrolle geraten oder dauerhaft weiterlaufen, stellt X-CMD ein "Sicherheitsnetz"-Werkzeug bereit: [`x gram`](https://x-cmd.com/mod/gram).

Dieses Werkzeug wirkt wie eine "Notbremse" und kann Folgendes:
- Erzwungene Beendigung: Beendet sofort alle zugehörigen Agent-Prozesse;
- Datensicherung: Archiviert die Speicherdaten des Agenten;
- Gründliche Bereinigung: Entfernt das ursprüngliche Ausführungsverzeichnis und schließt damit jedes Risiko einer automatischen Wiederherstellung aus.

Weiterführende Lektüre: [[0201] OpenClaw nicht als root ausführen! X-CMD v0.7.15 veröffentlicht: Alle laufenden Agents mit einem Befehl beenden](https://x-cmd.com/blog/260201)
:::

Dieses Tutorial führt dich Schritt für Schritt durch den Aufbau einer OpenClaw-Umgebung von Grund auf und bindet das Plugin `@m1heng-clawd/feishu` ein, um Feishu mit OpenClaw zu verbinden - so steuerst du OpenClaw direkt aus Feishu heraus.

## (Schritt 1) Einen Feishu-Bot erstellen

1. Öffne die Feishu Developer Console

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. Erstelle und veröffentliche eine Bot-Anwendung

![Bot-Anwendung erstellen](/de/image/mod/openclaw.6_1.webp)

3. Öffne die Anwendung, um AppID und App Secret zu erhalten

![AppID und App Secret holen](/de/image/mod/openclaw.6_2.webp)

4. Notiere dir AppID und App Secret für später

![AppID und App Secret notieren](/de/image/mod/openclaw.6_3.webp)

## (Schritt 2) OpenClaw installieren und konfigurieren

```bash
x openclaw --install
```

Gehe in die interaktive Ersteinrichtung von OpenClaw

```bash
openclaw onboard
```

Lege nur das zu verwendende KI-Modell fest

![Ersteinrichtung](/de/image/mod/openclaw.6_4.webp)

Wähle für den Chat-Kanal "Skip for now" ("jetzt überspringen")

![Chat-Kanal auswählen](/de/image/mod/openclaw.6_5.webp)

Ergänze die übrigen Einstellungen nach Bedarf.

Nach Abschluss der Ersteinrichtung öffnest du die Web-Chat-Oberfläche und sendest eine Nachricht, um zu testen, ob das KI-Modell richtig funktioniert.

![Ersteinrichtung abgeschlossen, Web-UI öffnen](/de/image/mod/openclaw.6_6.webp)

PS: Wenn die oben gezeigte Auswahl-Oberfläche nicht erscheint, ist der Dienst nicht gestartet. Mit dem folgenden Befehl kannst du den Dienst manuell starten und die Protokolle ansehen:

```bash
openclaw gateway --port 18789 --verbose
```

Sende eine Nachricht im Terminal oder im Web, um zu testen, ob das konfigurierte KI-Modell richtig funktioniert.

![Nachricht senden, um das KI-Modell zu testen](/de/image/mod/openclaw.6_7.webp)

## (Schritt 3) Das Plugin `@m1heng-clawd/feishu` installieren und den Feishu-Kanal hinzufügen

```bash
openclaw plugins install @m1heng-clawd/feishu
```

Konfiguriere die erhaltenen Zugangsdaten AppID und App Secret

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![Parameter des Feishu-Bots konfigurieren](/de/image/mod/openclaw.6_8.webp)

Starte neu, damit die Änderungen wirksam werden

```bash
openclaw gateway restart
```

Finde die Bot-Anwendung in Feishu und starte einen Chat

![Bot-Anwendung in Feishu finden und Chat starten](/de/image/mod/openclaw.6_9.webp)

![Chat starten](/de/image/mod/openclaw.6_10.webp)

Zum Schluss noch ein paar häufig verwendete Befehle:

```bash
openclaw gateway                 # Dienst starten
openclaw gateway stop            # Dienst stoppen
openclaw gateway restart         # Dienst neu starten
```
