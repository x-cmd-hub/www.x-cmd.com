---
url: /pl/mod/eget/rate.md
---
# x eget rate

Pokaż limit zapytań API GitHub


::: tip Obsługiwany jest tylko GitHub — api.github.com udostępnia punkt końcowy /rate_limit zwracający pozostały limit zapytań.
GitLab / Codeberg zgłaszają limit zapytań wyłącznie w nagłówkach HTTP każdej odpowiedzi, bez osobnego punktu końcowego zapytania, dlatego nie są obsługiwane.

Uwierzytelnianie przez EGET_GITHUB_TOKEN / GITHUB_TOKEN.
:::


## Przykłady

Pokaż limit zapytań API GitHub (pozostały / limit / czas resetowania)

```sh
x eget rate
```

Krótka nazwa równoważna domyślnemu github

```sh
x eget rate gh
```

## Użycie

```sh
x eget rate
```