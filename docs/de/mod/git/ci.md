---
url: /de/mod/git/ci.md
---
# x git ci

Änderungen am Repository aufzeichnen, mit optionaler KI-generierter Commit-Nachricht


::: tip Ohne `-m` wird automatisch KI aufgerufen, um auf Basis von `git diff` eine
Conventional-Commits-konforme Nachricht zu erzeugen.

Mit `-m` wird die angegebene Nachricht verwendet. Andere Argumente werden an

das native `git commit` weitergereicht.
:::


## Beispiele

Beispiel: Commit-Nachricht mit KI erzeugen (auf Basis von git diff)

```sh
x git ci
```

Beispiel: Mit angegebener Nachricht committen

```sh
x git ci -m 'feat: add user login'
```

Beispiel: -M mit --author kombinieren

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## Verwendung

```sh
x git ci|commit <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | erweitert die Optionen von `git commit` (--amend, --author, -S usw.) |
