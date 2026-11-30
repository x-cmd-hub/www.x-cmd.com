---
url: /de/mod/weixin/cookbook-1.md
---

# x weixin - Integration mit dem WeChat-ClawBot

Für Entwickler sind die Momente, in denen der Wille am meisten leidet, nicht das Beheben von Fehlern — sondern das Warten.

Warten darauf, dass ein Agent seine Aufgaben beendet, dass eine Datenbankmigration von mehreren hundert Gigabyte abgeschlossen ist, dass ein quälend langsamer Build endlich fertig paketiert ist. Ständig nachsehen, aus Angst, der Vorgang bricht unterwegs mit einem Fehler ab.
Wenn du mehrere Experimente gleichzeitig laufen lässt, ist das Schlimmste, zwischen dutzenden Tabs hin und her zu wechseln, um den Fortschritt zu prüfen.

`x weixin` ist für Agents und Automatisierungs-Workflows gedacht. Wenn deine Agents oder automatisierten Abläufe ihre Aufgaben beenden, schickst du Ausführungsberichte, erzeugte Grafiken oder sogar Screenshots von Fehlern direkt in dein WeChat.

![x weixin send](/de/image/mod/weixin_send.1.webp)

## Typische Anwendungsfälle

Wenn dein Claude Code, Codex oder andere Agents ihre Aufgaben beenden, schickst du dir selbst eine WeChat-Benachrichtigung — kein Starren auf den Bildschirm mehr.

```bash
# Benachrichtigung bei erfolgreicher Ausführung
x weixin send --text "✅ Aufgabe abgeschlossen"
```

Integriere es in CI/CD-Pipelines, um Code-Deployments und Testergebnisse in Echtzeit zu pushen — effizientere Zusammenarbeit im Team.

```bash
# Benachrichtigung bei erfolgreichem Deployment
x weixin send --text "🚀 Projekt erfolgreich bereitgestellt, Version: v1.2.3"
```

## Ersteinrichtung

Bevor du `x weixin` benutzt, musst du das Bot-Konto autorisieren.
Führe den folgenden Befehl aus und scanne den QR-Code mit WeChat.

```sh
x weixin login
```

Nach dem erfolgreichen Login werden die Zugangsdaten automatisch lokal gespeichert — bei späteren Nutzungen musst du dich nicht erneut anmelden.

![x weixin login](/de/image/mod/weixin_login.webp)

## Multimodale Nachrichten senden

Über Text hinaus unterstützt `x weixin` auch das Senden von Bildern, Dateien und Videos.

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## Nachrichten abhören: automatisierte Interaktionen ermöglichen

`x weixin` implementiert außerdem das Abhören von Nachrichten. Mit Long Polling empfängst du Nachrichten, die an den Bot gesendet wurden, in Echtzeit — damit sind verschiedene automatisierte Interaktionen möglich.

```sh
x weixin listen poll
```

Sobald du das Nachrichtenabhören startest, überwacht der Bot kontinuierlich eingehende Nachrichten. Abhängig vom Nachrichteninhalt kannst du Skripte schreiben, die automatische Antworten umsetzen, weitere Operationen auslösen und mehr.

![x weixin send](/de/image/mod/weixin_send.2.webp)

## Mehr entdecken

`x weixin` bietet weitere nützliche Funktionen:

::::ul
:::li Konfigurationsverwaltung (`--cfg`)
Bot-Konfiguration verwalten, einschließlich Tokens, Standardparametern und mehr
:::

:::li Profilverwaltung (`--cur`)
Getrennte Konfigurationsprofile für verschiedene Anwendungsfälle anlegen
:::

:::li Schnellsenden (`send`)
`x weixin send` ist eine Kurzform von `x weixin bot send`
:::
::::
