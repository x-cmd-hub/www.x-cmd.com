---
url: /de/mod/feishu/react.md
---
# x feishu react

Auf Feishu-Nachrichten lauschen und je nach angegebenem Modus automatisch antworten

## Beispiele

Im Standardmodus (Echo) starten und die Originalnachricht zurückgeben

```sh
x feishu react
```

Interaktiven REPL-Modus starten, Nachrichten als Befehle ausführen und die Ausgabe zurückgeben

```sh
x feishu react --runner repl
```

Einen einfachen Echo-Dienst starten, um die Kommunikation zu testen

```sh
x feishu react --runner echo
```

## Verwendung

```sh
x feishu react [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Zeitlimit für den Nachrichtenreaktor |
| `--runner` &lt;name&gt; |  | Ausführungsmodus des Reaktors |
