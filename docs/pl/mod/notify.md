---
url: /pl/mod/notify.md
---
# x notify

Wysyłaj powiadomienia pulpitu międzyplatformowe przy użyciu natywnego zaplecza systemu operacyjnego (macOS, Linux, Windows / WSL)


::: tip
Zależności zaplecza: osascript w macOS, notify-send (libnotify) w Linux, PowerShell w Windows / WSL.
:::

::: tip
Cudzysłowy i odwrotne ukośniki w msg i title są automatycznie escapowane zależnie od platformy.
:::

::: tip
Polecenie `display notification` w macOS nie obsługuje niestandardowych ikon; --icon jest ignorowany w macOS.
:::


## Przykłady

Przykład: wyślij powiadomienie z domyślnym tytułem

```sh
x notify "build finished"
```

Przykład: Użyj własnego tytułu powiadomienia

```sh
x notify --title "Build" "build finished"
```

Przykład: Użyj niestandardowej ikony w Linux/Windows

```sh
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## Użycie

```sh
x notify <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Treść powiadomienia |
