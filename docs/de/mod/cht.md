---
url: /de/mod/cht.md
---
# x cht

Der Inhalt stammt von cheat.sh. Im Vergleich zum Hilfedokument bietet dieses Modul umfassende und knappe Anwendungsbeispiele, die leicht zu finden sind, ähnlich wie „Spickzettel“.

## Beispiele

Beispiel: Spickzettel für den Befehl ls abrufen

```sh
x cht ls
```

Beispiel: Spickzettel für die Sprache Python abrufen

```sh
x cht python
```

Beispiel: Hallo-bezogene Beispiele für Python abrufen

```sh
x cht python/hello
```

Beispiel: nach Spickzetteln mit 'python' suchen

```sh
x cht -s python
```

Beispiel: 'python' rekursiv in allen Spickzetteln suchen

```sh
x cht -s -r python
```

Beispiel: Suche nach 'PYTHON', Groß-/Kleinschreibung ignorieren

```sh
x cht -s -i PYTHON
```

Beispiel: mit '.py' als Wortgrenze suchen

```sh
x cht -s -b .py
```

Beispiel: einsteigerfreundlichen Spickzettel für Python abrufen

```sh
x cht --learn python
```

Beispiel: Sammlung von Python-Einzeilern-Tricks abrufen

```sh
x cht 1line python
```

Beispiel: Sammlung merkwürdiger Python-Beispiele abrufen

```sh
x cht weirdness python
```

Beispiel: alle verfügbaren Spickzettel auflisten

```sh
x cht -l
```

Beispiel: Einführung und Nutzungsanleitung für cheat.sh anzeigen

```sh
x cht -i
```

## Verwendung

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Befehlsname, Programmiersprache und Spickzettel (wie python/hello) |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | Eine Sammlung einzeiliger Code-Snippets für Programmiersprachen |
| `--weirdness` |  | Eine Sammlung merkwürdiger Beispiele in Programmiersprachen |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-h`, `--help` | Hilfe zur Verwendung des Moduls cht anzeigen |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cht :intro](/de/mod/cht/:intro.md) | Einführung in cheat.sh mit den wichtigsten Fragen zur Nutzung |
| [x cht :list](/de/mod/cht/:list.md) | alle Spickzettel auflisten |
| [x cht --search](/de/mod/cht/--search.md) | Nach einem Stichwort suchen |
| [x cht :learn](/de/mod/cht/:learn.md) | zeigt einen learn-x-in-minutes-Sprachspickzettel, ideal für den Einstieg in die Sprache |
| [x cht :h](/de/mod/cht/:h.md) | Benutzerhandbuch für cheat.sh abrufen |
