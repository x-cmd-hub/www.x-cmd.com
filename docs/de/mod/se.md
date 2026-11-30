---
url: /de/mod/se.md
---
# x se

Stack Exchange durchsuchen und stöbern

## Beispiele

Beispiel: Nach Fragen zu 'how to use jq' suchen

```sh
x se search "how to use jq"
```

Beispiel: bash-Fragen auf Ask Ubuntu suchen

```sh
x se :au "bash loop"
```

Beispiel: python json auf Stack Overflow suchen

```sh
x se :so "python json"
```

Beispiel: Antwort auf die Frage mit ID 75261408 abrufen

```sh
x se question 75261408
```

Beispiel: Antworten auf Fragen interaktiv ansehen

```sh
x se question --app 75261408
```

Beispiel: Alle Antworten auf die Frage abrufen

```sh
x se question --showall 75261408
```

Beispiel: Antwort über die ID abrufen

```sh
x se answer 75261409
```

Beispiel: Alle unterstützten Sites auflisten

```sh
x se site ls
```

Beispiel: Domain der Site stackoverflow ansehen

```sh
x se site domain stackoverflow
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x se search](/de/mod/se/search.md) | Die Fragen durchsuchen, die bestimmte Kriterien erfüllen |
| [x se question](/de/mod/se/question.md) | Antwort auf die Frage abrufen |
| [x se answer](/de/mod/se/answer.md) | Die angegebene Antwort abrufen |
| [x se site](/de/mod/se/site.md) | Die Liste der Sites ansehen |
| [x se ddgo](/de/mod/se/ddgo.md) | Mit DuckDuckGo nach relevanten Informationen auf der Stack-Exchange-Website suchen |
