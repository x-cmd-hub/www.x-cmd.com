---
url: /pl/mod/advise.md
---
# x advise

Poprzez advise jso dostarcza podpowiedzi dla bieżącego polecenia (uzupełnianie, pomoc ...)


::: tip
W interaktywnej powłoce (zsh &gt; 5.0 lub bash) klawisz Tab daje informacje o uzupełnianiu
:::

::: tip Ustawienie zmiennej `___X_CMD_ADVISE_DISABLE` na 1 wyłącza funkcję uzupełniania poleceń advise.
Zmienna `___X_CMD_ADVISE_WITHOUT_DESC` ustawiona na 1 steruje brakiem wyświetlania opisów podczas automatycznego uzupełniania

Zmienna `___X_CMD_LANG` steruje językiem wyświetlanym podczas automatycznego uzupełniania (zh lub en)
:::

::: tip
Gdy zmienna `___X_CMD_ADVISE_ACTIVATION_ON_NON_POSIX_SHELL` jest ustawiona na 1, skonfigurowanie x-cmd w środowisku NON-POSIX SHELL (elv, fish, nu, onsh, tcsh) wywołuje aktywację wstrzykiwania advise.
:::


## Przykłady

Przykład: wyświetl specyfikację advise (szybki start dla AI)

```sh
x advise spec
```

Przykład: wypisać wczytane pliki advise jso

```sh
x advise ls
```

Przykład: wyświetl zawartość advise jso dla tldr

```sh
x advise cat tldr
```

Przykład: wczytaj konfigurację uzupełniania dla polecenia

```sh
x advise init tldr tldr/advise.jso
```

Przykład: zaktualizuj wszystkie pakiety uzupełniania

```sh
x advise man update all
```

Przykład: użyj Carapace jako zewnętrznego narzędzia do uzupełniania

```sh
x advise addon use carapace
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x advise ls](/pl/mod/advise/ls.md) | Wyświetl wszystkie dostępne pliki advise jso |
| [x advise rm](/pl/mod/advise/rm.md) | Usuń wskazane wczytane pliki advise jso; puste usuwa wszystkie domyślnie |
| [x advise which](/pl/mod/advise/which.md) | Zwraca ścieżkę odpowiadającą wczytanemu plikowi advise jso |
| [x advise cat](/pl/mod/advise/cat.md) | Wyświetla wskazany plik advise jso. |
| [x advise init](/pl/mod/advise/init.md) | Wczytaj uzupełnianie poleceń przy użyciu pliku advise jso |
| [x advise addon](/pl/mod/advise/addon.md) | Wybierz, czy używać narzędzi zewnętrznych do uzupełniania poleceń |
| [x advise spec](/pl/mod/advise/spec.md) | Wyświetl dokumentację specyfikacji advise |
| [x advise man](/pl/mod/advise/man.md) | Zarządzanie plikami advise jso dla x-cmd/advise i bash/zsh-completion |
| [x advise autoload](/pl/mod/advise/autoload.md) | Zarządzanie trybem automatycznego wczytywania uzupełniania poleceń x-cmd |
