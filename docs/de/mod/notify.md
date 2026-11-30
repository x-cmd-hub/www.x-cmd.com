---
url: /de/mod/notify.md
---
# x notify

Senden Sie plattformübergreifende Desktop-Benachrichtigungen über das native Backend des Betriebssystems (macOS, Linux, Windows / WSL)


::: tip
Backend-Abhängigkeiten: osascript unter macOS, notify-send (libnotify) unter Linux, PowerShell unter Windows / WSL.
:::

::: tip
Anführungszeichen und Backslashes in msg und title werden plattformspezifisch automatisch escaped.
:::

::: tip
Das macOS-Kommando `display notification` unterstützt keine eigenen Symbole; --icon wird unter macOS ignoriert.
:::


## Beispiele

Beispiel: Eine Benachrichtigung mit dem Standardtitel senden

```sh
x notify "build finished"
```

Beispiel: Einen eigenen Benachrichtigungstitel verwenden

```sh
x notify --title "Build" "build finished"
```

Beispiel: Ein eigenes Symbol unter Linux/Windows verwenden

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## Verwendung

```sh
x notify <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Benachrichtigungsnachricht |
