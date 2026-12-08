---
url: /pl/mod/nano.md
---
# x nano

Opakowuje edytor nano z automatyczną instalacją na żądanie. W systemie macOS po wykryciu systemowego pico (przebranego za nano) automatycznie przełącza się na bogatszy GNU nano. Obsługuje wszystkie natywne argumenty wiersza poleceń nano.


::: tip Aby umieścić kursor w konkretnym wierszu pliku, poprzedź numer wiersza znakiem
'+' przed nazwą pliku. Numer kolumny można dodać po przecinku.

Gdy nazwa pliku to '-', nano czyta dane ze standardowego wejścia.
:::

::: tip W systemie macOS systemowy "nano" to w rzeczywistości pico, który nie potrafi wczytywać
plików konfiguracyjnych nanorc. To polecenie automatycznie wykrywa pico i pobiera GNU nano

do bezpośredniego użycia bez wpływu na system.
:::


## Przykłady

Edytuj myfile.txt w nano

```sh
x nano myfile.txt
```

Otwórz plik i umieść kursor w wierszu 10

```sh
x nano +10 myfile.txt
```

Otwórz plik i umieść kursor w wierszu 10, kolumnie 5

```sh
x nano +10,5 myfile.txt
```

Otwórz menu z dokumentacją nano i odnośnikami do zasobów

```sh
x nano --open
```

## Użycie

```sh
x nano <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#n` | Rozszerza polecenie `nano` i jego opcje |
