---
url: /de/mod/weixin/react.md
---
# x weixin react

WeChat-Nachrichten abhören und anhand des angegebenen Modus automatisch antworten

## Beispiele

Im Standardmodus (Echo) starten und die Originalnachricht zurückgeben

```sh
x weixin react
```

Interaktiven REPL-Modus starten, Nachrichten als Befehle ausführen und die Ausgabe zurückgeben

```sh
x weixin react --runner repl
```

Einen einfachen Echo-Dienst starten, um die Kommunikation zu testen

```sh
x weixin react --runner echo
```

## Verwendung

```sh
x weixin react [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--timeout` &lt;ms&gt; |  | Zeitlimit für den Nachrichten-Reaktor |
| `--runner` &lt;name&gt; |  | Ausführungsmodus des Reaktors |
