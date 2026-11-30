---
url: /de/mod/openclaw/cookbook-8.md
---

# WxWork-Roboter konfigurieren

::: danger ⚠️ Sicherheitswarnung
OpenClaw (früher Clawdbot) und die agentenbezogenen Funktionen können gewisse Risiken bergen.<br>Um zu verhindern, dass Agenten außer Kontrolle geraten oder ständig weiterlaufen, stellt X-CMD ein "Notfall-Werkzeug" namens [`x gram`](https://x-cmd.com/mod/gram) bereit.

Dieses Werkzeug dient als "Notbremse" und kann:
- Erzwungenes Abschalten: Beendet sofort alle zugehörigen Agent-Prozesse;
- Datensicherung: Archiviert die Speicherdaten des Agenten;
- Gründliche Bereinigung: Entfernt das ursprüngliche Ausführungsverzeichnis und schließt damit jedes Risiko einer automatischen Wiederherstellung aus.

Weiterführende Lektüre: [[0201] clawdbot openclaw NICHT als root verwenden! x-cmd veröffentlicht 0.7.15, ein Befehl für alle laufenden Agents](https://x-cmd.com/blog/260201)
:::

Dieses Tutorial führt dich Schritt für Schritt durch den Aufbau von OpenClaw von Grund auf und bindet das Plugin `@wecom/wecom-openclaw-plugin` ein, um WxWork mit OpenClaw zu verbinden - so steuerst du OpenClaw direkt aus WxWork heraus.

## (Schritt 1) Einen WxWork-Smart-Roboter erstellen

1. Klicke im WxWork-Client auf "Workbench" - "Smart Robot", dann auf "Create Robot" - "Manual Creation", und wähle zum Erstellen den API-Modus

![Roboter erstellen](/de/image/mod/openclaw.8_1.webp)
![API-Modus zum Erstellen auswählen](/de/image/mod/openclaw.8_2.webp)

2. Wähle die Erstellung im Modus "Long Connection", hole dir die **Bot-ID** und das **Secret** und speichere sie für später auf

![Long Connection wählen und Zugangsdaten holen](/de/image/mod/openclaw.8_3.webp)

## (Schritt 2) OpenClaw installieren und konfigurieren

Die meisten haben OpenClaw schon installiert und eingerichtet, deshalb gehe ich hier nicht darauf ein. Falls du es noch nicht installiert oder eingerichtet hast, findest du die Anleitung über den Link unten:

- [Ersteinrichtung](/de/mod/openclaw/cookbook-2.md)

## (Schritt 3) WxWork-Kanal hinzufügen

Konfiguriere die erhaltene Bot-ID und das erhaltene Secret

```bash
x qywx init
```

![Roboter konfigurieren](/de/image/mod/openclaw.8_4.webp)


Verbinde dich mit WxWork

```bash
x openclaw --setup qywx
```

![Verbindung zu WxWork wird hergestellt](/de/image/mod/openclaw.8_5.webp)


Sende eine Nachricht an deinen Roboter, dann erhältst du einen Konfigurationsschlüssel. Paare den Roboter anschließend mit dem folgenden Befehl:

```bash
x openclaw pairing approve wecom <pairing code>
```

![Bestätigung der erfolgreichen Paarung](/de/image/mod/openclaw.8_6.webp)

Nach der erfolgreichen Paarung kannst du mit deinem Lobster chatten

![Chatten mit dem Lobster](/de/image/mod/openclaw.8_7.webp)
