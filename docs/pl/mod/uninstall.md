---
url: /pl/mod/uninstall.md
---
# x uninstall

Szybko wykryj zainstalowane oprogramowanie w różnych systemach operacyjnych i je odinstaluj.


::: tip
Obecnie obsługiwani są tylko następujący menedżerowie pakietów: brew, scoop, apt, dnf, apk, pacman, pixi, xpkg.
:::


## Przykłady

Użyj aplikacji interaktywnej, aby wyświetlić zainstalowane oprogramowanie i je odinstalować

```sh
x uninstall
```

Odinstaluj bat zainstalowany przez brew

```sh
x uninstall brew bat
```

Odinstaluj x-cmd

```sh
x uninstall self
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x uninstall ls](/pl/mod/uninstall/ls.md) | Wypisz oprogramowanie zainstalowane przez systemowych i zewnętrznych menedżerów pakietów |
| [x uninstall rm](/pl/mod/uninstall/rm.md) | Odinstaluj oprogramowanie zainstalowane przez wskazanego menedżera pakietów |
| [x uninstall self](/pl/mod/uninstall/self.md) | Odinstaluj x-cmd |
