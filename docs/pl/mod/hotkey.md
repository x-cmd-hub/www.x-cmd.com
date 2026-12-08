---
url: /pl/mod/hotkey.md
---
# x hotkey

Przypisz skróty klawiszowe do przydatnych widżetów w Bash/Zsh



  co (Ctrl+X):          Wysyłaj błędy "command not found" do AI w celu uzyskania pomocy

  fzf-history (Ctrl+R): Rozmyte wyszukiwanie w historii poleceń za pomocą FZF

  fzf-file (Ctrl+T):    Interaktywne wyszukiwanie plików za pomocą FZF

  fzf-cd (Alt+C):       Szybkie przechodzenie między katalogami za pomocą FZF


::: tip
Obsługuje wyłącznie środowiska Bash i Zsh
:::


## Przykłady

Wypróbuj tymczasowo widget co. Naciśnij Ctrl+X, aby uzyskać pomoc od AI

```sh
x hotkey try co
```

Trwale włącz skróty. Ctrl+R historia, Ctrl+T pliki, Alt+C katalogi

```sh
x hotkey use fzf-history fzf-file fzf-cd
```

Usuń fzf-cd z autostartu. Nadal możliwe do użycia teraz, po ponownym otwarciu shella Alt+C przestanie działać

```sh
x hotkey unuse fzf-cd
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x hotkey try](/pl/mod/hotkey/try.md) | Wypróbuj tymczasowo skróty. Znikają po ponownym otwarciu shella |
| [x hotkey use](/pl/mod/hotkey/use.md) | Trwale włącz skróty |
| [x hotkey unuse](/pl/mod/hotkey/unuse.md) | Usuń skróty z autostartu (bieżąca sesja nadal działa, po ponownym otwarciu shella przestają działać) |
| [x hotkey co](/pl/mod/hotkey/co.md) | Konfiguracja widżeta asystenta AI |
