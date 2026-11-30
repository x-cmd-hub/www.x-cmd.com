---
url: /de/mod/openclaw/cookbook-7.md
---

## 🛠️ Schnellstart: Baue deinen privaten KI-Assistenten

::: danger ⚠️ Sicherheitswarnung
OpenClaw (früher Clawdbot) und seine agentenbezogenen Funktionen können gewisse Risiken bergen.<br>Um zu verhindern, dass Agenten außer Kontrolle geraten oder dauerhaft weiterlaufen, stellt X-CMD das "Notfall-Werkzeug" [`x gram`](https://x-cmd.com/mod/gram) bereit.

Dieses Werkzeug kann als "Notbremse" dienen und folgende Operationen ausführen:
- Erzwungenes Herunterfahren: Beendet sofort alle zugehörigen Agent-Prozesse;
- Datensicherung: Archiviert die Speicherdaten des Agenten;
- Gründliche Bereinigung: Leert das ursprüngliche Ausführungsverzeichnis und schließt damit das Risiko einer automatischen Wiederherstellung aus.

Weiterführende Lektüre: [[0201] clawdbot openclaw nicht als root verwenden! x-cmd veröffentlicht 0.7.15, ein Befehl für alle laufenden Agents](https://x-cmd.com/blog/260201)
:::

### 🛠️ OpenClaw installieren

Mit x-cmd installierst du Abhängigkeiten und Skill-Werkzeuge mit einem einzigen Befehl und machst aus dem komplexen Installationsprozess einen einzigen Schritt:

```sh
x openclaw --install
```

⚠️ OpenClaw ist zwar äußerst leistungsfähig, passt sich aber noch nicht perfekt an heimische Ökosysteme an und greift auf sensible Berechtigungen zur Computersteuerung zu. **Wir raten dir dringend davon ab, es auf Rechnern mit wichtigen Daten zu installieren.**

---

### Ollama zum Steuern von OpenClaw verwenden

Wenn du Ollama noch nicht hast, installierst du es mit `x ollama install`.

#### 1. Ein lokales Modell herunterladen

Für einen schnellen Test nehmen wir in dieser Demo llama3.2:3b:

```bash
x ollama pull llama3.2:3b
```

Offizielle Empfehlung: Für eine bessere logische Ausführung empfiehlt es sich, Modelle mit einem großen Kontextfenster zu verwenden (64k Tokens oder mehr).

#### 2. Konfiguration und Start per Klick

Ein einziger Befehl erledigt die Konfiguration und startet das Gateway:

```bash
x ollama launch openclaw
```

![Ollama verwenden](/de/image/mod/openclaw.7_1.webp)

Bestätige im geöffneten interaktiven Terminal das Modell und drücke Tab, um zum nächsten Schritt zu gelangen:

- Für bereits eingerichtete OpenClaw-Nutzer: OpenClaw ruft direkt das gewählte lokale Modell auf und startet damit das Gateway. Du kannst anschließend `http://127.0.0.1:18789` im Browser aufrufen, um zu testen, ob die Bereitstellung funktioniert hat.
- Für OpenClaw-Einsteiger: Das System erkennt fehlende Konfigurationen und wechselt automatisch in den "Onboarding-Assistenten", der dich durch die Initialisierung führt. Mit den Schritten unten schließt du die Konfiguration ab.

### OpenClaw konfigurieren (Erste Nutzung)

Wenn du das zum ersten Mal startest, folge diesen Schritten für die Grundeinstellungen:

#### 1. Konfigurationsmodus wählen

Nach dem Lesen und Akzeptieren der Bedingungen wählen wir "Quickstart":

*   **Quickstart**: Führt dich automatisch durch die Grundeinstellungen, die sich später mit dem Befehl `configure` ändern lassen.
*   **Manuell**: Für fortgeschrittene Nutzer, die einzelne Details selbst einstellen wollen.

#### 2. Wähle dein KI-Modell

Wähle im Schritt "Config handling" die Option "Use existing values", damit das im `launch`-Befehl angegebene Ollama-Modell übernommen wird.

#### 3. Konfiguration der sozialen Software überspringen (optional)

Der Assistent fragt, ob du soziale Software konfigurieren möchtest. Um schnell voranzukommen, können wir diesen Schritt vorerst **überspringen** und uns erst einmal auf die Web-Oberfläche konzentrieren.

![Konfiguration sozialer Software](/de/image/mod/openclaw.6_5.webp)

### 4. Skills und Hooks konfigurieren

Während des Assistenten fragt das System, ob du voreingestellte "Skills" konfigurieren möchtest.

*   **Skill-Installation**: Du kannst die Installation einfach bestätigen. Der Assistent fragt meist, welchen Paketmanager du nutzen möchtest; wenn Node.js installiert ist, wähle **npm**.
*   **Funktionen auswählen**: Du kannst Skills anhand ihrer Beschreibungen auswählen oder sie einfach überspringen (du kannst sie später im Gespräch jederzeit installieren).

![Skills konfigurieren](/de/image/mod/openclaw.2_2.webp)

Zum Schluss fragt der Assistent, ob du die folgenden drei wichtigen Plugins aktivieren möchtest. Es empfiehlt sich, alle drei zu aktivieren:

*   **`boot-md` (Bootstrapping)**: Lädt bei jedem Start des Bots automatisch einen Markdown-Text. Eigene Regeln, Vorlieben oder Projekt-Hintergrund kannst du hier hinterlegen.
*   **`command-logger` (Befehlsprotokoll)**: Zeichnet die wichtigen Operationen auf, die du im Terminal ausführst. Sehr nützlich für die Fehlersuche und für spätere Nachvollziehbarkeit.
*   **`session-memory` (Sitzungsspeicher)**: Speichert den Chat-Zustand, damit sich der Bot nach einem Neustart an den vorherigen Kontext "erinnert".

Wähle nach der Konfiguration **Web UI** und rufe `http://127.0.0.1:18789` im Browser auf, um zu testen, ob die Bereitstellung funktioniert hat.

---

Lokale Modelle ≠ allmächtig. In puncto "absoluter Intelligenz" hinken sie den Cloud-Flaggschiffen womöglich noch hinterher, in den drei Dimensionen **Sicherheit, Kontrollierbarkeit und niedrige Kosten** sind lokale Modelle aber überlegen.

Wenn ein KI-Agent anfängt, deinen Rechner zu übernehmen, sind **Privatsphäre und Kosten eindeutig wichtiger als Modellranglisten.** Ollama + OpenClaw ist vielleicht nicht die schillerndste Lösung, aber eine, bei der du dich "langfristig gut aufgehoben" fühlst.
