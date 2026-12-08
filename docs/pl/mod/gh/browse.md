---
url: /pl/mod/gh/browse.md
---
# x gh browse

Otwórz źródła GitHub w przeglądarce internetowej

## Przykłady

Użyj przeglądarki, aby otworzyć repozytorium GitHub bieżącego katalogu

```sh
x gh browse
```

Użyj przeglądarki, aby otworzyć wskazany repozytorium GitHub &lt;owner&gt;/&lt;repo&gt;

```sh
x gh browse --repo <owner>/<repo>
```

Użyj przeglądarki, aby otworzyć zgłoszenie &lt;issue-number&gt; we wskazanym repozytorium GitHub &lt;owner&gt;/&lt;repo&gt;

```sh
x gh browse --repo <owner>/<repo> <issue-number>
```

## Użycie

```sh
x gh browse|b <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | numer zgłoszenia lub pull request |
