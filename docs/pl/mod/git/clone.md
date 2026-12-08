---
url: /pl/mod/git/clone.md
---
# x git clone

Pełne klonowanie ze wszystkimi opcjami, po klonowaniu automatycznie stosuje gitconfig


::: tip `clone` to pełna komenda klonowania obsługująca wszystkie opcje `git clone`.
Po sklonowaniu automatycznie przechodzi do katalogu i stosuje `x git config apply`.

Obsługuje różne skróty URL:
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → automatycznie uzupełniane domyślnym właścicielem
:::


## Użycie

```sh
x git clone <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka lub URL repozytorium (obsługuje skróty :gh/:gt/:gl) |
| `#2` | katalog |
