---
url: /de/mod/openclaw/cookbook-3.md
---

# Konfiguration 2: OpenClaw mit sozialen Apps verbinden 🦞

::: danger ⚠️ Sicherheitswarnung
OpenClaw (früher Clawdbot) und die agentenbezogenen Funktionen können bestimmte Risiken bergen.<br>Um zu verhindern, dass Agenten außer Kontrolle geraten oder dauerhaft weiterlaufen, stellt X-CMD das Werkzeug als "letzten Ausweg" bereit: [`x gram`](https://x-cmd.com/mod/gram).

Dieses Werkzeug dient als "Notbremse" und kann folgende Operationen ausführen:
- Zwangsabschaltung: Beendet sofort alle zugehörigen Agentenprozesse;
- Datensicherung: Archiviert die Speicherdaten des Agenten;
- Gründliche Bereinigung: Löscht das ursprüngliche Laufzeitverzeichnis und beseitigt damit das Risiko einer automatischen Wiederherstellung.

Weiterlesen: [[0201] Nutze clawdbot openclaw nicht auf root! x-cmd 0.7.15 bringt einen Befehl, um alle laufenden Agents zu beenden](https://x-cmd.com/blog/260201)
:::

Glückwunsch, du hast den letzten Konfigurationsschritt erreicht. Hier ist etwas Geduld nötig.

Der Kern von OpenClaw ist ein **Gateway**. Egal mit welcher Software du dich verbindest, alle Informationen laufen am Ende zusammen und werden von diesem Gateway verarbeitet.

Für einen leichten Einstieg empfehlen wir zuerst WhatsApp und Telegram; wenn du von Festlandchina aus zugreifst, sind Feishu (Lark) und WeChat Work die bessere Wahl.

## 1. Leitfaden zur Auswahl der sozialen Plattform

Aus der Sicht auf Bedienbarkeit und Funktionsumfang haben wir die beliebten Kanäle nebeneinander verglichen:

| Soziale Software | Konfigurationsaufwand | Eigener Server | Hinweise |
| --- | --- | --- | --- |
| **WhatsApp** | ⭐ (Scannen zum Nutzen) | Nicht nötig | Die einfachste Konfigurationsmethode -- Hinweis: In Festlandchina nicht verfügbar |
| **Telegram** | ⭐⭐ (Erfordert Bot-Konfiguration) | Nicht nötig | Sobald dieser Bot konfiguriert ist, ergeben sich später viele weitere Möglichkeiten, x-cmd und andere Agents auszuprobieren, sehr empfehlenswert -- Hinweis: In Festlandchina nicht verfügbar |
| **Discord** | ⭐⭐⭐ (Entwicklermodus) | Nicht nötig | Erfordert das Anlegen einer Discord-Anwendung, das Beschaffen eines Bot-Tokens und die passende Konfiguration |
| **Feishu (Lark)** | ⭐⭐⭐ | Nicht nötig | Erfordert die Installation von Plugins und eine Backend-Konfiguration. Die beste Konfigurationsmethode in Festlandchina, sehr empfehlenswert |
| **WeChat Work** | ⭐⭐⭐⭐ | **Erforderlich** | Erfordert eine Backend-Konfiguration, die komplexer ist |
| **iMessage** | ⭐⭐⭐ | Nicht nötig | Hinweis: Du brauchst zwei iMessage-Konten, um die Konfiguration abzuschließen |

![Create a bot application](/de/image/mod/openclaw.5_2.webp)

Für die gebräuchlichsten Apps haben wir Anleitungen erstellt:

- [Mit WhatsApp verbinden](/de/mod/openclaw/cookbook-4.md)
- [Mit Telegram verbinden](/de/mod/openclaw/cookbook-5.md)
- [Mit Feishu (Lark) verbinden](/de/mod/openclaw/cookbook-6.md)

Unsere Anleitungen werden laufend aktualisiert. Du kannst die Methode wählen, die zu dir passt. Weitere Verbindungsmethoden kommen später dazu.

## 2. Grundkonzepte: die "ungeschriebenen Regeln", die du kennen musst

Bevor du mit dem Konfigurieren beginnst, solltest du die folgende Designlogik von OpenClaw verstehen:

### 🔒 Sichere Kopplung

Damit dein Bot nicht von Fremden belästigt wird, aktiviert OpenClaw standardmäßig den **Kopplungsmodus**.

*   **Erster Kontakt**: Wenn du dem Bot zum ersten Mal auf einem neuen Kanal (z. B. Telegram) eine Nachricht schickst, antwortet er mit einem Kopplungscode.
*   **Autorisierungsbestätigung**: Du musst auf dem OpenClaw-Host `openclaw pairing approve <channel> <code>` ausführen, um die Verbindung herzustellen.

![Secure Pairing](/de/image/mod/openclaw.5_4.webp)

### 🤖 Unabhängige Unterhaltungen vs. Isolation von Gruppenchats

*   **Private Nachrichten (DMs)**: Sie teilen sich standardmäßig die `main`-Session des Agenten.
*   **Gruppenchats (Groups)**: Jede Gruppe hat eine eigene Session-ID, damit sich die Kontexte nicht vermischen.
*   **Mention-Antwort**: In Gruppenchats muss OpenClaw in der Regel **@erwähnt** werden, um zu antworten – so vermeidet es Spam.

## FAQ

### Q1: Kann ich nur eine soziale App auswählen?

Nein, du kannst mehrere soziale Apps konfigurieren. OpenClaw bezeichnet jede Verbindung zu einer anderen sozialen App als Kanal.

### Q2: Warum antwortet mein Bot nicht?

Bitte gehe in dieser Reihenfolge vor:

1.  **`openclaw doctor` ausführen**: Das ist das beste Selbstdiagnosewerkzeug und findet die meisten Konfigurationsfehler.
2.  **Intent prüfen**: Wenn es Discord ist, prüfe, ob die Message Content Intent aktiviert ist.
3.  **Kopplung prüfen**: Sieh nach, ob das Terminal darauf wartet, dass du `pairing approve` eingibst.

### Q3: Kann ich es ohne soziale App nutzen?

Ja, du kannst dem Bot Nachrichten direkt über das Backend von OpenClaw schicken. Du musst aber ein Passwort einrichten und bei einem öffentlichen oder unsicheren Netzwerk am besten ein SSL-Zertifikat. Details findest du in Konfiguration 1.
