---
url: /de/mod/openclaw/cookbook-1.md
---

# openclaw schnell installieren

::: danger
⚠️ Sicherheitshinweis
OpenClaw (früher Clawdbot genannt) und seine agentenbezogenen Funktionen können bestimmte Risiken mit sich bringen. Damit Agenten nicht außer Kontrolle geraten oder endlos weiterlaufen, stellt X-CMD ein Werkzeug als "letzten Ausweg" bereit: [`x gram`](https://x-cmd.com/mod/gram).

Dieses Werkzeug dient als "Notbremse" und kann folgende Aktionen ausführen:
- Zwangsabschaltung: Beendet sofort alle zugehörigen Agentenprozesse
- Datensicherung: Archiviert die Speicherdaten des Agenten
- Vollständige Bereinigung: Löscht das ursprüngliche Laufzeitverzeichnis und beseitigt damit das Risiko einer automatischen Wiederherstellung

Weiterlesen: [[0201] Nutze clawdbot openclaw nicht auf root! x-cmd 0.7.15 bringt einen Befehl, um alle laufenden Agents zu beenden](https://x-cmd.com/blog/260201)
:::

## Schnellübersicht

```bash
# Wenn du x-cmd noch nicht installiert hast, führe diesen Befehl aus
eval "$(curl https://get.x-cmd.com)"

# Wenn du auf macOS bist, aber kein brew hast, kannst du brew vorher installieren
x install brew

# Installiert openclaw sowie die aktuellen Versionen der Befehle und Umgebungen, die gängige Skills brauchen
x openclaw --install
```

## Ausführliche Erklärung

### Wenn du x-cmd noch nicht installiert hast, öffne einfach dein Terminal:

x-cmd ist eine Komplettlösung für die Kommandozeile mit starken Funktionen für Menschen und für KI. Außerdem vereinfacht sie die Installation vieler Werkzeuge.

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
Wenn du immer noch nicht weißt, wie die Installation läuft, schau bei https://x-cmd.com/start nach
:::

Für das openclaw-Modul brauchst du unter Umständen eine neuere x-cmd-Version, führe dazu Folgendes aus:

```bash
x upgrade beta
```

### clawdbot/openclaw installieren

Um clawdbot/openclaw besser nutzen zu können, haben wir das openclaw-Modul gebaut. Nutzer können es mit einem Klick installieren und verwenden:

```bash
x openclaw --install
```

![openclaw-install](/de/image/mod/openclaw.1_1.webp)

::: warning
Dieser Befehl installiert nicht nur openclaw, sondern auch die gängigen Befehlswerkzeuge, die zum Ausführen von openclaw nötig sind, etwa Kommunikationswerkzeuge. Wenn du auf macOS bist, ruft er außerdem brew auf, um macOS-spezifische Werkzeuge zu installieren
:::

Ohne brew kannst du `x i brew` ausführen, um brew schnell zu installieren:

![install-brew](/de/image/mod/openclaw.1_2.webp)

## Nächster Schritt -- Konfiguration

::: info
Keine Sorge, das ist ebenfalls einfach, es braucht nur etwas mehr Geduld
:::
