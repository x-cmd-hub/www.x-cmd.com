---
url: /pl/mod/starship/cookbook-1.md
---

# x starship - Upiększ swój terminal

## Interaktywny podgląd motywów terminala

`x starship` to rozszerzony moduł stworzony dla [starship](https://starship.rs). Wystarczy wykonać poniższe polecenie, aby otworzyć interaktywną aplikację z podglądem różnych motywów terminala.

```sh
x starship
```

![x starship](/pl/image/mod/starship.1_1.webp)

::: tip
W aplikacji interaktywnej po lewej stronie widać nazwy motywów, a po prawej efekty danego motywu. Po wybraniu motywu naciśnięciem Enter możesz zastosować wskazany motyw terminala
:::

## Podgląd aktualnie używanego motywu

Poniższe polecenie pokazuje aktualnie używany motyw terminala:

```sh
x starship current
```

![x starship current](/pl/image/mod/starship.1_2.webp)

## Ustawianie motywu

Moduł `x starship` ma wbudowane różne motywy terminala. Wszystkie dostępne motywy możesz zobaczyć poleceniem `x starship ls`.

Jeśli chcesz zmienić motyw terminala, użyj polecenia `x starship use`, aby zastosować nowy motyw w środowisku globalnym:

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## Różne motywy w różnych środowiskach

`x starship` pozwala wskazać różne motywy dla różnych środowisk terminala, co ułatwia rozróżnianie ich od siebie.

```sh
# Ustaw motyw jetpack w środowisku terminala VSCode
x starship use --vscode jetpack

# Ustaw motyw pastel-powerline w środowisku Windows Terminal
x starship use --windows pastel-powerline
```

Możesz też ustawić różne motywy dla różnych środowisk shella.

```sh
# Ustaw motyw 'pastel-powerline' w środowisku PowerShell
x starship use --shell powershell pastel-powerline

# Ustaw motyw 'jetpack' w środowisku Fish Shell
x starship use --shell fish jetpack
```

## Dostosowywanie motywu terminala

Moduł `x starship` obsługuje motywy terminala tworzone przez użytkownika. Możesz stworzyć własny motyw terminala i zastosować go poleceniem `x starship use`.

```sh
x starship use /path/to/my-theme.json
```

::: info
x starship obsługuje pliki motywów w formacie JSON
:::

---
[Więcej] Aby dowiedzieć się więcej o module starship, odwiedź oficjalną stronę x-cmd - x-cmd.com/mod/starship
