---
url: /de/mod/gh/codeurl.md
---
# x gh codeurl

GitHub-Quell-URL abrufen

## Beispiele

Roh-URL der README.md für den Standard-Branch des Repositories x-cmd/x-cmd abrufen

```sh
x gh codeurl https://github.com/x-cmd/x-cmd
```

Roh-URL der Datei LICENSE/LICENSE.txt im Branch X des Repositories x-cmd/x-cmd abrufen

```sh
x gh codeurl https://github.com/x-cmd/x-cmd/blob/X/LICENSE/LICENSE.txt
```

Roh-URL des Wiki-Artikels GitHub-Actions für das Repository koalaman/shellcheck abrufen

```sh
x gh codeurl https://github.com/koalaman/shellcheck/wiki/GitHub-Actions
```

## Verwendung

```sh
x gh codeurl <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Ressourcen-Adresse, die mit https://github.com beginnt |
