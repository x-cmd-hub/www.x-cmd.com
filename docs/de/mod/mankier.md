---
url: /de/mod/mankier.md
---
# x mankier

Ein Kommandozeilen-Client zum Suchen und Durchsuchen von ManKier-Man-Seiten über die ManKier-API. Weitere Informationen zu ManKier finden Sie unter https://www.mankier.com/about

## Beispiele

"Beispiel: tar-Befehl und seine Optionen erklären"

```sh
x mankier explain "tar -czvf"
```

"Beispiel: Optionen des Befehls 'jq -cr' erklären"

```sh
x mankier explain jq -cr
```

"Beispiel: nach man-Seiten suchen, die mit 'ls' beginnen"

```sh
x mankier query ls
```

"Beispiel: nach regex-bezogenen man-Seiten mit interaktiver Benutzeroberfläche suchen"

```sh
x mankier query --app regex
```

"Beispiel: ausführliche man-Seite für jq.1 abrufen"

```sh
x mankier page jq.1
```

"Beispiel: nvme über DDGo auf der ManKier-Website suchen"

```sh
x mankier : nvme
```

"Beispiel: Inhalt des Abschnitts NAME aus der man-Seite von tar abrufen"

```sh
x mankier section NAME tar
```

"Beispiel: alle Referenzlinks der man-Seite von tar abrufen"

```sh
x mankier ref tar
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mankier explain](/de/mod/mankier/explain.md) | Shell-Befehl erklären |
| [x mankier query](/de/mod/mankier/query.md) | man-Seiten durchsuchen |
| [x mankier page](/de/mod/mankier/page.md) | Details zu einer man-Seite abrufen |
| [x mankier section](/de/mod/mankier/section.md) | Inhalt eines Abschnitts einer man-Seite abrufen |
| [x mankier ref](/de/mod/mankier/ref.md) | Alle Verbindungen zu und von einer man-Seite abrufen |
| [x mankier ddgo](/de/mod/mankier/ddgo.md) | Relevante Informationen auf der ManKier-Website mit DuckDuckGo suchen |
