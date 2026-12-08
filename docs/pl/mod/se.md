---
url: /pl/mod/se.md
---
# x se

Przeszukuj i przeglądaj Stack Exchange

## Przykłady

Przykład: wyszukaj pytania o 'how to use jq'

```sh
x se search "how to use jq"
```

Przykład: wyszukaj pytania o bash na Ask Ubuntu

```sh
x se :au "bash loop"
```

Przykład: wyszukaj python json na Stack Overflow

```sh
x se :so "python json"
```

Przykład: pobierz odpowiedź na pytanie o ID 75261408

```sh
x se question 75261408
```

Przykład: interaktywnie przeglądaj odpowiedzi na pytania

```sh
x se question --app 75261408
```

Przykład: pobierz wszystkie odpowiedzi na pytanie

```sh
x se question --showall 75261408
```

Przykład: pobierz odpowiedź po ID

```sh
x se answer 75261409
```

Przykład: wyświetl wszystkie obsługiwane witryny

```sh
x se site ls
```

Przykład: wyświetl domenę witryny stackoverflow

```sh
x se site domain stackoverflow
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x se search](/pl/mod/se/search.md) | Szukaj pytań spełniających określone kryteria |
| [x se question](/pl/mod/se/question.md) | Pobierz odpowiedź na pytanie |
| [x se answer](/pl/mod/se/answer.md) | Pobierz wskazaną odpowiedź |
| [x se site](/pl/mod/se/site.md) | Zobacz listę witryn |
| [x se ddgo](/pl/mod/se/ddgo.md) | Szukaj istotnych informacji w witrynie Stack Exchange za pomocą DuckDuckGo |
