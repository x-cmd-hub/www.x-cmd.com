---
url: /de/mod/openclaw/cookbook-5.md
---

# Telegram-Bot konfigurieren

::: danger ⚠️ Sicherheitswarnung
OpenClaw (früher Clawdbot) und seine Agent-bezogenen Funktionen können inhärente Risiken bergen.<br>
Damit Agents nicht außer Kontrolle geraten oder unerwartet weiterlaufen, stellt X-CMD ein "Sicherheitsnetz"-Werkzeug bereit: [`x gram`](https://x-cmd.com/mod/gram).

Dieses Werkzeug wirkt wie eine "Notbremse" und kann Folgendes:
- Erzwungene Beendigung: Beendet sofort alle zugehörigen Agent-Prozesse;
- Datensicherung: Archiviert die Speicherdaten des Agenten;
- Gründliche Bereinigung: Entfernt das ursprüngliche Ausführungsverzeichnis und schließt damit jedes Risiko einer automatischen Wiederherstellung aus.

Weiterführende Lektüre: [[0201] OpenClaw nicht als root ausführen! X-CMD v0.7.15 veröffentlicht: Alle laufenden Agents mit einem Befehl beenden](https://x-cmd.com/blog/260201)
:::

Dieses Tutorial führt dich Schritt für Schritt durch den Aufbau einer openclaw-Umgebung von Grund auf und bindet einen Telegram-Bot als Chat-Einstiegspunkt ein.

## (Schritt 1) Einen Telegram-Bot erstellen

1. Füge den Kanal [BotFather](https://t.me/botfather) hinzu

2. Sende den Befehl /newbot und folge den Abfragen, um Namen und Benutzernamen des Bots festzulegen (muss mit "bot" enden).
- Nach der erfolgreichen Erstellung liefert BotFather ein API Token. Kopiere es und speichere es.

![BotFather](/de/image/mod/openclaw.5_1.webp)

## (Schritt 2) openclaw installieren und konfigurieren

```bash
x openclaw --install
```

Gehe in die interaktive Ersteinrichtung von openclaw

```bash
x openclaw onboard
```

Lege nur das zu verwendende KI-Modell fest

![Ersteinrichtung](/de/image/mod/openclaw.6_4.webp)

Wähle "Telegram" als Chat-Kanal und gib das Telegram-Bot-Token ein.

![Telegram-Chat-Kanal auswählen](/de/image/mod/openclaw.5_2.webp)

Ergänze die übrigen Einstellungen nach Bedarf.

Nach Abschluss der Ersteinrichtung öffnest du die Web-Chat-Oberfläche und sendest eine Nachricht, um zu testen, ob das KI-Modell richtig funktioniert.

![Ersteinrichtung abgeschlossen, Web-UI öffnen](/de/image/mod/openclaw.6_6.webp)

PS: Wenn die oben gezeigte Auswahl-Oberfläche nicht erscheint, ist der Dienst nicht gestartet. Mit den folgenden Befehlen kannst du den Dienst manuell starten und die Protokolle anzeigen.

```bash
# Wenn er nicht normal startet, führe den folgenden Befehl aus
x openclaw gateway --port 18789 --verbose # Das Schließen des Terminals stoppt den Dienst ebenfalls

# Starte den Dienst im Hintergrund
x openclaw gateway --port 18789 --verbose & # Das Schließen des Terminals lässt den Dienst weiterlaufen
```

Sende eine Nachricht im Terminal oder im Web, um zu testen, ob das konfigurierte KI-Modell richtig funktioniert.

![Nachricht senden, um das KI-Modell zu testen](/de/image/mod/openclaw.6_7.webp)

## Telegram-Bot mit openclaw paaren

- Standardmäßig ist der openclaw-Bot kein öffentlicher Bot. Er muss erst per Nachricht gepaart werden, bevor er normal nutzbar ist.
1. Sende /start im Chat mit dem Telegram-Bot. Der Bot gibt einen Pairing-Code zurück. Führe entsprechend dem Hinweis den folgenden Befehl aus.
```bash
openclaw pairing approve telegram <code>
```
![Telegram-Pairing-Code](/de/image/mod/openclaw.5_3.webp)

![Ergebnis des openclaw-Pairings](/de/image/mod/openclaw.5_4.webp)

2. Damit sind alle Schritte erledigt. Du kannst jetzt fröhlich mit dem KI-Bot chatten.

![Chat starten](/de/image/mod/openclaw.5_5.webp)


Zum Schluss noch ein paar häufig verwendete Befehle:

```bash
openclaw gateway                 # Dienst starten
openclaw gateway stop            # Dienst stoppen
openclaw gateway restart         # Dienst neu starten
```
