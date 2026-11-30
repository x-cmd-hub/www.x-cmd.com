---
url: /de/mod/eget/rate.md
---
# x eget rate

GitHub-API-Ratenlimit anzeigen


::: tip Nur GitHub wird unterstützt — api.github.com bietet einen Endpunkt /rate_limit, der die verbleibende Kontingentmenge zurückgibt.
GitLab / Codeberg melden das Rate-Limit nur über HTTP-Header pro Antwort, ohne eigenständigen Abfrage-Endpunkt, daher werden sie nicht unterstützt.

Authentifizierung über EGET_GITHUB_TOKEN / GITHUB_TOKEN.
:::


## Beispiele

GitHub-API-Ratenlimit anzeigen (verbleibend / Limit / Zurücksetzungszeit)

```sh
x eget rate
```

Kurzname, gleichwertig zum Standard github

```sh
x eget rate gh
```

## Verwendung

```sh
x eget rate
```