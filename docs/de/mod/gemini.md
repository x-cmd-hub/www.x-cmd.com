---
url: /de/mod/gemini.md
---
# x gemini

Gemini-AI-Modelle verwenden


::: tip
- Gemini API-Schlüssel abrufen: https://aistudio.google.com/app/api-keys
- In der interaktiven Umgebung `x gemini init` zur Initialisierung der Konfiguration verwenden. Die Konfiguration wird lokal gespeichert.
- Mit dem Befehl `x gemini --cfg apikey=<apikey>` einen Zugriffsschlüssel hinzufügen.
- Er kann schnell über den Befehl @gemini verwendet werden
- Hinweis: Das x-cmd-Modul gemini (einschließlich @gemini) basiert auf der Gemini API, nicht auf dem offiziellen Google gemini-cli. Um die offizielle CLI zu verwenden, `x env use gemini-cli` ausführen und dann den Befehl `gemini` verwenden
:::


## Beispiele

Git-Commit-Nachrichten erzeugen

```sh
git diff | @gemini generate a suitable Git commit message that follows the Conventional Commits format
```

Den Dateiinhalt ins Chinesische übersetzen (mit Alias)

```sh
@gemini --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Ein Bild an die KI hochladen und Inhalt erzeugen (mit Alias)

```sh
@gemini --file pic.jpg  what is it
```

Den Inhalt der Datei ins Chinesische übersetzen

```sh
x gemini chat request --file ./abstract.en.md --file ./content.en.md Translate to chinese
```

Die Anzahl der verbrauchten Tokens berechnen

```sh
x gemini chat request --count --file ./abstract.en.md Translate to chinese
```

Alle Modelle auflisten

```sh
x gemini model ls
```

Chat auf Grundlage der Wikipedia-Inhalte zu CentOS

```sh
x wkp extract CentOS | @gemini
```
## Einführung



Das Gemini-Modul ist das Kommandozeilen-Werkzeug für Googles großes Modell Gemini, angetrieben von x-cmd und umgesetzt vor allem mit posix shell, awk und curl.

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gemini init](/de/mod/gemini/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x gemini --cfg](/de/mod/gemini/--cfg.md) | Konfigurationselemente wie apikey usw. verwalten |
| [x gemini --cur](/de/mod/gemini/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x gemini model](/de/mod/gemini/model.md) | Modellinformationen abrufen |
| [x gemini chat](/de/mod/gemini/chat.md) | Mit Gemini chatten |
| [x gemini gg](/de/mod/gemini/gg.md) | Google-Suchtool in Gemini AI aufrufen, standardmäßig keine URL der Suchergebnisquelle ausgeben |
| [x gemini cli](/de/mod/gemini/cli.md) | Verwendung der offiziell von Google veröffentlichten Gemini CLI |
