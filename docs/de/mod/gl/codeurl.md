---
url: /de/mod/gl/codeurl.md
---
# x gl codeurl

GitLab-Quell-URL abrufen

## Beispiele

Die Roh-URL der README.md des Standardbranches des Repositories x-cmd/x-cmd abrufen

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd
```

Die Roh-URL der Datei LICENSE/LICENSE.txt im Branch X des Repositories x-cmd/x-cmd abrufen

```sh
x gl codeurl https://codeberg.org/x-cmd/x-cmd/src/branch/X/LICENSE/LICENSE.txt
```

## Verwendung

```sh
x gl codeurl <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Die Ressourcenadresse, die mit https://gitlab.com beginnt |
