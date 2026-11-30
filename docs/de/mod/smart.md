---
url: /de/mod/smart.md
---
# x smart

smartctl ist ein Werkzeug zur Steuerung und Überwachung von Festplatten und wird zur Überprüfung des Festplattenzustands verwendet, einschließlich der SMART-Daten (Self-Monitoring, Analysis, and Reporting Technology).

Dieses Modul soll Benutzern helfen, das Werkzeug smartctl ohne Installation schnell zu nutzen, und bietet eine interaktive Möglichkeit, lokale Festplattengeräte aufzulisten, damit Benutzer leicht die zu überprüfende Festplatte auswählen können.


::: tip Der smartctl-Befehl muss mit Root-Rechten ausgeführt werden, um auf die SMART-Daten der Festplatte zugreifen zu können.
Wenn Sie ein Linux-Benutzer sind, wird automatisch das sudo-Modul aufgerufen, um den Befehl auszuführen, ohne dass Sie das Präfix sudo hinzufügen müssen
:::


## Beispiele

Alle verfügbaren Festplattenpfade auflisten

```sh
x smart --ls
```

Eine interaktive Benutzeroberfläche öffnen, um die Festplatte auszuwählen und alle SMART-Informationen anzuzeigen

```sh
x smart
```

zeigt unter macOS alle SMART-Informationen der Festplatte /dev/disk0 an

```sh
x smart -a /dev/disk0
```

Mit Gemini auf Basis der SMART-Informationen der Festplatte einen Bericht erstellen

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

Eine interaktive Gemini-Sitzung öffnen, um die SMART-Informationen der Festplatte zu besprechen

```sh
x smart -a /dev/disk0 | @gemini
```

Die Website smartmontools.com nach Inhalten zu "Disk Health" durchsuchen und die Suchergebnisse in einem interaktiven Tabellenformat anzeigen.

```sh
x smart : disk health
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x smart --app](/de/mod/smart/--app.md) | Alle SMART-Informationen der Festplatte interaktiv anzeigen |
| [x smart --ls](/de/mod/smart/--ls.md) | Verfügbare Festplattenpfade auflisten |
| [x smart ddgo](/de/mod/smart/ddgo.md) | Mit DuckDuckGo auf der Website smartmontools.com nach relevanten Informationen suchen |
