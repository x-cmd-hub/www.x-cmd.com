---
url: /pl/mod/git/ci.md
---
# x git ci

zapisuj zmiany w repozytorium z opcjonalną wiadomością commita wygenerowaną przez AI


::: tip Bez `-m` automatycznie wywoływane jest AI, które na podstawie `git diff` generuje
wiadomość zgodną z Conventional Commits.

Z `-m` używana jest wskazana wiadomość. Pozostałe argumenty są przekazywane do natywnego `git commit`.
:::


## Przykłady

Przykład: wygeneruj wiadomość commita przez AI (na podstawie git diff)

```sh
x git ci
```

Przykład: zatwierdź z podaną wiadomością

```sh
x git ci -m 'feat: add user login'
```

Przykład: połącz -m z --author

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## Użycie

```sh
x git ci|commit <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | rozszerza opcje `git commit` (--amend, --author, -S itd.) |
