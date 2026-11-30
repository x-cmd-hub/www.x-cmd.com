---
url: /de/mod/qywx/react.md
---
# x qywx react

Auf WXwork-Nachrichten lauschen und automatisch gemäß dem angegebenen Modus antworten

## Beispiele

Im Standardmodus (Echo) starten und die Originalnachricht zurückgeben

```sh
x qywx react
```

Interaktiven REPL-Modus starten, Nachrichten als Befehle ausführen und Ausgabe zurückgeben

```sh
x qywx react --runner repl
```

Einfachen Echo-Dienst starten, um die Kommunikation zu testen

```sh
x qywx react --runner echo
```

## Verwendung

```sh
x qywx react [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Zeitüberschreitung für den Nachrichtenreaktor |
| `--runner` &lt;name&gt; |  | Ausführungsmodus des Reaktors |
