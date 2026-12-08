---
url: /pl/mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - Upiększ swój terminal

## Interaktywny podgląd motywów terminala

`x ohmyposh` to rozszerzony moduł stworzony dla [oh-my-posh](https://ohmyposh.dev). Wystarczy wykonać poniższe polecenie, aby otworzyć aplikację interaktywną z podglądem różnych motywów terminala.

```sh
x ohmyposh
```

![x ohmyposh](/pl/image/mod/ohmyposh.1_1.webp)

::: tip
W aplikacji interaktywnej po lewej stronie widać nazwy motywów, a po prawej efekty danego motywu. Po wybraniu motywu i naciśnięciu Enter możesz zastosować wskazany motyw terminala
:::

## Podgląd aktualnie używanego motywu

Poniższe polecenie pokazuje aktualnie używany motyw terminala:
```sh
x ohmyposh current
```

![x ohmyposh current](/pl/image/mod/ohmyposh.1_2.webp)

## Ustawianie motywu

Moduł `x ohmyposh` ma wbudowane `120+` motywów terminala. Wszystkie dostępne motywy możesz zobaczyć poleceniem `x ohmyposh ls`.

Jeśli chcesz zmienić motyw terminala, użyj polecenia `x ohmyposh use`, aby zastosować nowy motyw w środowisku globalnym:

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## Różne motywy w różnych środowiskach

`x ohmyposh` pozwala wskazać różne motywy terminala dla różnych środowisk, co ułatwia rozróżnianie ich od siebie.

```sh
# Ustaw motyw half-life w środowisku terminala VSCode
x ohmyposh use --vscode half-life

# Ustaw motyw blueish w środowisku Windows Terminal
x ohmyposh use --windows blueish
```

Możesz też ustawić różne motywy dla różnych środowisk shella.
```sh
# Ustaw motyw 'montys' w środowisku PowerShell
x ohmyposh use --shell powershell montys

# Ustaw motyw 'half-life' w środowisku Fish Shell
x ohmyposh use --shell fish half-life
```

## Dostosowywanie motywu terminala

Moduł `x ohmyposh` obsługuje motywy terminala tworzone przez użytkownika. Możesz stworzyć własny motyw terminala i zastosować go poleceniem `x ohmyposh use`.

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
x ohmyposh obsługuje pliki motywów w formacie JSON
:::

---
[Więcej] Aby dowiedzieć się więcej o module ohmyposh, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/ohmyposh
