---
url: /de/mod/git/clone.md
---
# x git clone

Vollständiges Klonen mit allen Optionen, gitconfig wird nach dem Klonen automatisch angewendet


::: tip `clone` ist der voll funktionsfähige Klon-Befehl und unterstützt alle Optionen von `git clone`.
Nach dem Klonen wird automatisch in das Verzeichnis gewechselt und `x git config apply` ausgeführt.

Unterstützt verschiedene URL-Kürzel:
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → wird automatisch mit dem Standard-Owner vervollständigt
:::


## Verwendung

```sh
x git clone <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Repository-Pfad oder URL (unterstützt :gh/:gt/:gl-Kürzel) |
| `#2` | Verzeichnis |
