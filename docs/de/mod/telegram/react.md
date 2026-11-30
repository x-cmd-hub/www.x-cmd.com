---
url: /de/mod/telegram/react.md
---
# x telegram react

Auf Telegram-Nachrichten lauschen und automatisch im angegebenen Modus antworten

## Beispiele

Im Standardmodus (Echo) starten und die Originalnachricht zurückgeben

```sh
x telegram react
```

Interaktiven REPL-Modus starten, Nachrichten als Befehle ausführen und die Ausgabe zurückgeben

```sh
x telegram react --runner repl
```

Einen einfachen Echo-Service starten, um die Kommunikation zu testen

```sh
x telegram react --runner echo
```

## Verwendung

```sh
x telegram react [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Zeitlimit für den Nachrichten-Reactor |
| `--runner` &lt;name&gt; |  | Ausführungsmodus des Reaktors |
