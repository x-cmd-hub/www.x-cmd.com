---
url: /de/mod/openclaw/cookbook-4.md
---

# 🚀 Schnellstart: OpenClaw auf WhatsApp nutzen

::: danger ⚠️ Sicherheitswarnung
OpenClaw (früher Clawdbot) und seine Agenten-Funktionen können inhärente Risiken bergen.<br>
Um zu verhindern, dass Agenten außer Kontrolle geraten oder unerwartet weiterlaufen, stellt X-CMD ein "Sicherheitsnetz"-Werkzeug bereit: [`x gram`](https://x-cmd.com/mod/gram).

Dieses Werkzeug wirkt als "Notbremse" und kann Folgendes:
- Sofortiges Beenden: Beendet sofort alle zugehörigen Agentenprozesse;
- Datensicherung: Archiviert die Speicherdaten des Agenten;
- Tiefgreifende Bereinigung: Entfernt das ursprüngliche Ausführungsverzeichnis und beseitigt damit das Risiko einer automatischen Wiederherstellung.

Weiterlesen: [[0201] OpenClaw nicht als root ausführen! X-CMD v0.7.15 veröffentlicht: Alle laufenden Agents mit einem Befehl beenden](https://x-cmd.com/blog/260201)
:::

Du möchtest einen immer verfügbaren KI-Assistenten auf WhatsApp? Ob er dir beim Schreiben von Code hilft, Dokumente übersetzt oder einfach plaudert, **OpenClaw** (früher Clawdbot) bringt die Fähigkeiten großer Modelle über das WhatsApp-Web-Protokoll direkt auf dein Handy.

Dieses Tutorial führt dich direkt in die Praxis und lässt die mühsame Theorie weg.

## 🛠️ Erster Schritt: clawdbot/openclaw installieren

Um clawdbot/openclaw besser nutzen zu können, haben wir das openclaw-Modul gebaut. Nutzer können es mit einem einzigen Befehl installieren und verwenden:

```bash
x openclaw --install
```

Beachte, dass dieser Befehl neben openclaw auch die gängigen Kommandozeilenwerkzeuge installiert, die zum Ausführen von openclaw nötig sind, etwa Sende- und Empfangswerkzeuge. Wenn du auf macOS bist, nutzt er außerdem brew, um macOS-spezifische Werkzeuge zu installieren.

> Ohne brew kannst du `x i brew` ausführen, um brew schnell zu installieren.

---

## Mit dem offiziellen Assistenten konfigurieren

```bash
x openclaw onboard
```

### 1. Konfigurationsmodus wählen

Nach dem Start liest du die Bedingungen und stimmst ihnen zu, dann siehst du zwei Optionen:

*   **Quickstart**: Empfohlene Option. Führt dich automatisch durch die Grundeinstellungen, die sich später über `x openclaw configure` ändern lassen.
*   **Manual**: Für fortgeschrittene Nutzer, die Details anpassen möchten.

Hier wählen wir **Quickstart**.

### 2. Wähle dein KI-Modell

Je nach Status deines API-Kontos wählst du den passenden Anbieter (OpenAI, Gemini, Claude, Kimi usw.) und die konkrete Modellversion.

![Configure Model](/de/image/mod/openclaw.2_1.webp)

### 3. Mit WhatsApp verbinden (QR-Code scannen und anmelden)

Wenn du in diesem Schritt WhatsApp auswählst, zeigt das Terminal einen QR-Code an. Öffne WhatsApp auf deinem Handy -> **Einstellungen** -> **Verknüpfte Geräte** -> **Gerät verknüpfen** und scanne den QR-Code im Terminal.
Nach erfolgreichem Scan zeigt das Terminal `WhatsApp logged in` an.

![Configure Model](/de/image/mod/openclaw.5_2.webp)

### 4. Skills und Hooks einrichten

Während des Assistenten fragt das System, ob vordefinierte "Skills" eingerichtet werden sollen.

*   **Skill-Installation**: Du kannst die Installation einfach bestätigen. Der Assistent fragt meist, welchen Paketmanager du nutzen möchtest; wenn Node.js installiert ist, wähle **npm**.
*   **Features auswählen**: Du kannst anhand der Beschreibungen deine bevorzugten Skills auswählen oder sie überspringen (du kannst sie später immer noch im Chat installieren).

![Configure Skills](/de/image/mod/openclaw.2_2.webp)

Zum Schluss fragt der Assistent, ob du die folgenden drei wichtigen Plugins aktivieren möchtest; es empfiehlt sich, alle drei zu aktivieren:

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

Ist der Dienst gestartet, kannst du auf WhatsApp mit deinem KI-Assistenten chatten.

![Connect test](/de/image/mod/openclaw.4_1.webp)

---

## ❓ Häufige Fragen (FAQ)

| Frage | Lösung |
| :------- | :------- |
| **QR-Code zeigt zerstörte Zeichen?** | Versuche, das Terminalfenster zu vergrößern, oder wechsle auf ein UTF-8-fähiges Terminal (z. B. iTerm2, VS Code Terminal). |
| **Häufige Verbindungsabbrüche?** | Stelle sicher, dass das Gerät mit OpenClaw nicht in den Ruhezustand geht und eine stabile Netzwerkverbindung hat. |
| **Der Bot antwortet nicht?** | Prüfe die Logs von `x openclaw serve`. Wenn es ein Gruppenchat ist, musst du den Bot standardmäßig **@erwähnen**, damit er antwortet. |
