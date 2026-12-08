---
url: /pl/mod/top.md
---
# x top

Wyświetla informacje o procesach w czasie rzeczywistym z rozszerzonym interaktywnym interfejsem.

Automatycznie używa bottom (btm) w celu lepszej wizualizacji, jeśli jest dostępny.

W środowiskach bez TTY korzysta z systemowego polecenia top.


::: tip W trybie interaktywnym bottom zostanie pobrany automatycznie. Jeśli chcesz go odinstalować, możesz użyć polecenia 'x env gc bottom'.
Więcej informacji o bottom znajdziesz na https://x-cmd.com/pkg/bottom
:::


## Przykłady

Przykład: Uruchom interaktywny podgląd procesów za pomocą bottom

```sh
x top
```

Przykład: Jawnie uruchom podgląd procesów bottom

```sh
x top btm
```

Przykład: Bezpośrednio uruchom systemowe polecenie top

```sh
x top --
```

Przykład: Uruchom bottom w trybie podstawowym

```sh
x top btm --basic
```

Przykład: Sprawdź, czy wyjście jest przekierowywane, i wróć do systemowego top

```sh
echo test | x top
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x top btm](/pl/mod/top/btm.md) | Uruchom podgląd procesów bottom |
| [x top --](/pl/mod/top/--.md) | Bezpośrednio uruchom systemowe polecenie top |
