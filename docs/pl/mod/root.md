---
url: /pl/mod/root.md
---
# x root

Zarządzanie katalogiem głównym x-cmd

## Przykłady

Pokaż rzeczywistą ścieżkę, na którą wskazuje katalog główny x-cmd

```sh
x root repoint
```

Przenieś folder instancji głównej do ~/disk2/x-cmd-root; pierwotna ścieżka ___X_CMD_ROOT pozostaje dowiązaniem symbolicznym wskazującym na niego

```sh
x root repoint apply ~/disk2/x-cmd-root
```

Cofnij repoint, przenosząc folder instancji głównej z powrotem na ścieżkę domyślną

```sh
x root repoint revoke
```

Wypisz wszystkie kluczowe zmienne x-cmd i odpowiadające im ścieżki katalogów

```sh
x root
```

Aktywuj dowiązanie dotconfig i przenieś konfigurację do ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x root ls](/pl/mod/root/ls.md) | Wypisz wszystkie kluczowe zmienne x-cmd i odpowiadające im ścieżki katalogów |
| [x root repoint](/pl/mod/root/repoint.md) | Zarządzanie tym, dokąd rzeczywiście wskazuje katalog główny x-cmd (`___X_CMD_ROOT`) — przeniesienie folderu instancji głównej w inne miejsce z pozostawieniem dowiązania symbolicznego w pierwotnej lokalizacji |
| [x root dotconfig](/pl/mod/root/dotconfig.md) | Zmapuj konfigurację modułów x-cmd do ~/.config, aby ułatwić globalną synchronizację z narzędziami takimi jak chezmoi |
