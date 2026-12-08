---
url: /pl/mod/root/dotconfig.md
---
# x root dotconfig

Zmapuj konfigurację modułów x-cmd do ~/.config, aby ułatwić globalną synchronizację z narzędziami takimi jak chezmoi

## Przykłady

Aktywuj dowiązanie dotconfig i przenieś konfigurację do ~/.config/x-cmd-cfg

```sh
x root dotconfig activate
```

Zobacz bieżący stan dowiązania dotconfig

```sh
x root dotconfig status
```

Sprawdź, czy dotconfig jest aktywne

```sh
x root dotconfig isactivated
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x root dotconfig activate](#x-root-dotconfig-activate) | Aktywuj dowiązanie dotconfig: przenieś katalog konfiguracji do ~/.config/x-cmd-cfg i utwórz dowiązanie symboliczne |
| [x root dotconfig isactivated](#x-root-dotconfig-isactivated) | Sprawdź, czy dowiązanie dotconfig jest aktywne |
| [x root dotconfig status](#x-root-dotconfig-status) | Pokaż bieżący stan dowiązania dotconfig |


### x root dotconfig activate

Aktywuj dowiązanie dotconfig: przenieś katalog konfiguracji do ~/.config/x-cmd-cfg i utwórz dowiązanie symboliczne


- **Użycie**:

```sh
x root dotconfig activate
```

### x root dotconfig isactivated

Sprawdź, czy dowiązanie dotconfig jest aktywne


- **Użycie**:

```sh
x root dotconfig isactivated
```

### x root dotconfig status

Pokaż bieżący stan dowiązania dotconfig


- **Użycie**:

```sh
x root dotconfig status
```