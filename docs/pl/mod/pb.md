---
url: /pl/mod/pb.md
---
# x pb

Uniwersalne narzędzie schowka dla wiersza poleceń. Obsługuje macOS (pbcopy/pbpaste),

Windows (clip/powershell), Linux (xclip/xsel/wl-copy) i Termux.

Automatycznie wykrywa platformę i używa OSC52 dla sesji SSH.


::: tip
Obsługiwane: macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## Przykłady

Kopiuj zawartość potoku do schowka (domyślnie)

```sh
echo "hello" | x pb
```

Kopiuj tekst argumentów do schowka

```sh
x pb c hello world
```

Wklej zawartość schowka

```sh
x pb p
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pb c](/pl/mod/pb/c.md) | Kopiuj wyjście wiersza poleceń do schowka |
| [x pb p](/pl/mod/pb/p.md) | Wklej zawartość schowka do wiersza poleceń |
