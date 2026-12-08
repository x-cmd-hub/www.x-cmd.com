---
url: /pl/mod/abox/rebuild.md
---
# x abox rebuild

Przebuduj obraz abox z bazy ubuntu, pomijając pamięć podręczną


::: tip Instaluje curl, jq, sqlite3, git, openssh, tmux, doas, a przez --xenv instaluje claude-code, codex, opencode.
--no-cache wymusza ponowne wykonanie warstw apt i instalacji xenv od zera.
:::


## Przykłady

Wymuś przebudowanie obrazu abox

```sh
x abox rebuild
```

## Użycie

```sh
x abox rebuild
```