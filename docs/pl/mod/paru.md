---
url: /pl/mod/paru.md
---
# x paru

`x paru` to narzędzie rozszerzające dla pomocnika AUR `paru`, zaprojektowane dla użytkowników Arch Linux.

W znaczny sposób upraszcza proces wyszukiwania, wybierania i instalowania pakietów, integrując `fzf` — potężne interaktywne narzędzie do wyszukiwania rozmytego.

Enkapsuluje typowe funkcje `paru` w bardziej intuicyjne podkomendy, takie jak `ls` (wypisywanie zainstalowanych pakietów) i `info` (wyświetlanie szczegółowych informacji o pakiecie), zapewniając użytkownikom sprawniejsze i przyjemniejsze zarządzanie pakietami.

## Przykłady

Użyj fzf jako interaktywnego interfejsu do wyboru aplikacji, które chcesz zainstalować

```sh
x paru fz
```

Pokaż szczegóły pakietu 'x-cmd'

```sh
x paru info x-cmd
```

Pokaż listę pakietów

```sh
x paru ls
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x paru fz](/pl/mod/paru/fz.md) | Używa fzf jako interaktywnego interfejsu do wyboru aplikacji, które chcesz zainstalować |
| [x paru ls](/pl/mod/paru/ls.md) | Pokaż listę pakietów |
| [x paru info](/pl/mod/paru/info.md) | Pokaż szczegółowe informacje o pakiecie |
