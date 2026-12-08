---
url: /pl/mod/git/cl.md
---
# x git cl

Lekkie klonowanie, pomija duże pliki LFS (GIT_LFS_SKIP_SMUDGE=1)


::: tip `cl` to lekka wersja `clone`, ustawia GIT_LFS_SKIP_SMUDGE=1, aby pominąć pliki LFS.
Dobra do szybkiego przeglądania kodu repozytorium bez dużych plików.

Do pełnego klonowania (wraz z plikami LFS) użyj `clone`.
:::


## Przykłady

Przykład: lekkie klonowanie repozytorium z GitHuba, pomiń LFS

```sh
x git cl :gh/x-cmd/x-cmd
```

## Użycie

```sh
x git cl <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka lub URL repozytorium (obsługuje skróty :gh/:gt/:gl) |
| `#2` | katalog |
