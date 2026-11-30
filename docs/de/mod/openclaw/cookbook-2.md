---
url: /de/mod/openclaw/cookbook-2.md
---

# Konfiguration 1: Mit einem großen Sprachmodell verbinden und die Verwaltungsseite schnell nutzen

::: danger ⚠️ Sicherheitswarnung
OpenClaw (früher Clawdbot) und seine Agenten-Funktionen können inhärente Risiken bergen.<br>
Um zu verhindern, dass Agenten außer Kontrolle geraten oder unerwartet weiterlaufen, stellt X-CMD ein "Sicherheitsnetz"-Werkzeug bereit: [`x gram`](https://x-cmd.com/mod/gram).

Dieses Werkzeug wirkt als "Notbremse" und kann Folgendes:
- Sofortiges Beenden: Beendet sofort alle zugehörigen Agentenprozesse;
- Datensicherung: Archiviert die Speicherdaten des Agenten;
- Tiefgreifende Bereinigung: Entfernt das ursprüngliche Ausführungsverzeichnis und beseitigt damit das Risiko einer automatischen Wiederherstellung.

Weiterlesen: [[0201] OpenClaw nicht als root ausführen! X-CMD v0.7.15 veröffentlicht: Alle laufenden Agents mit einem Befehl beenden](https://x-cmd.com/blog/260201)
:::

Die Konfiguration ist nicht schwer, sie braucht nur etwas Geduld ~ Um den Ablauf systematischer und leichter verständlich zu machen, haben wir die Konfiguration in zwei Hauptabschnitte geteilt:

1. Um dich mit dem KI-Gehirn zu verbinden, musst du die Authentifizierung für den Zugriff auf große Sprachmodelle einrichten.
2. Um Informationen aus sozialen Apps zu empfangen, musst du die Anmeldeauthentifizierung für die jeweilige soziale App einrichten.

Unser Tutorial führt dich zuerst durch Schritt 1: Ist das erledigt, kannst du im Terminal oder in der Weboberfläche schnell Testnachrichten senden, der erste Meilenstein ist erreicht, und danach bindest du die sozialen Apps an.

Hinweis: Der etwas aufwendigere zweite Schritt ist nicht zwingend nötig -- wenn du einen eigenen Server hast und Nachrichten direkt über die Verwaltungsseite sendest.
<!--

## OpenAI-, Claude- und Gemini-API-KEY konfigurieren

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

## Nutze den offiziellen Assistenten für die Konfiguration

```bash
x openclaw onboard
```

### 1. Konfigurationsmodus wählen

Nach dem Start liest du die Bedingungen und stimmst ihnen zu, dann siehst du zwei Optionen:

*   **Quickstart**: Empfohlene Option. Führt dich automatisch durch die Grundeinstellungen, die sich später über `x openclaw configure` ändern lassen.
*   **Manual**: Für fortgeschrittene Nutzer, die einzelne Punkte anpassen möchten.

Hier wählen wir **Quickstart**.

### 2. Wähle dein KI-Modell

Je nach Status deines API-Kontos wählst du den passenden Anbieter (OpenAI, Gemini, Claude, Kimi usw.) und die konkrete Modellvariante.

![Configure Model](/de/image/mod/openclaw.2_1.webp)

### 3. Konfiguration sozialer Apps überspringen (optional)

Der Assistent fragt, ob du soziale Apps einrichten möchtest. Um schnell voranzukommen, können wir diesen Schritt vorerst **überspringen** und zuerst die Weboberfläche zum Laufen bringen.

![Social Software Configuration](/de/image/mod/openclaw.6_5.webp)

### 4. Skills und Hooks einrichten

Während des Assistenten fragt das System, ob du vordefinierte "Skills" einrichten möchtest.

*   **Skill-Installation**: Du kannst die Installation einfach bestätigen. Der Assistent fragt meist, welchen Paketmanager du nutzen möchtest; wenn Node.js installiert ist, wähle **npm**.
*   **Features auswählen**: Du kannst anhand der Beschreibungen deine bevorzugten Skills auswählen oder sie direkt überspringen (du kannst sie später immer noch im Chat installieren).

![Configure Skills](/de/image/mod/openclaw.2_2.webp)

Zum Schluss fragt der Assistent, ob du die folgenden drei wichtigen Plugins aktivieren möchtest. Es empfiehlt sich, alle drei zu aktivieren:

*   **`boot-md` (Boot Guide)**: Lädt bei jedem Start des Bots automatisch einen Markdown-Text. Hier kannst du eigene Regeln, Vorlieben oder Projekthintergrund hinterlegen.
*   **`command-logger` (Command Log)**: Zeichnet die wichtigsten Operationen auf, die du im Terminal ausführst. Sehr nützlich für Fehlersuche und spätere Nachprüfung.
*   **`session-memory` (Session Memory)**: Speichert den Chat-Zustand, sodass sich der Bot nach einem Neustart an den vorherigen Kontext "erinnern" kann.

## Gateway starten

Nach der Konfiguration führst du den folgenden Befehl aus, um den Dienst zu starten:

```bash
x openclaw gateway
```

![Start Gateway](/de/image/mod/openclaw.2_3.webp)

Wenn dein System Linux ist und systemd nicht installiert ist, startest du den Dienst mit diesem Befehl:

```bash
x openclaw start
```

Der erste Meilenstein ist erreicht! Öffne deinen Browser und rufe http://127.0.0.1:18789/chat auf. Du kannst jetzt in der Weboberfläche mit deinem KI-Assistenten arbeiten.

## Schütze deinen Server mit SSL

Wenn du auf einem eigenen Server mit eigener Domain arbeitest, kannst du mit certbot ein SSL-Zertifikat ausstellen, um deinen Server zu schützen.

```bash
# certbot installieren
x env use certbot
certbot
```
