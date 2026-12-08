---
url: /pl/mod/theme/cookbook-1.md
---

<Terminal demo="/cookbook/mod/theme.1.en.json" size="large" />

# x theme (1) - Upiększ swój terminal

## Interaktywny podgląd motywów terminala

Moduł `x theme` pozwala zmieniać sposób wyświetlania znaku zachęty w wierszu poleceń oraz schematy kolorów interaktywnych komponentów `x-cmd`, dzięki czemu terminal staje się przyjemniejszy dla oka i bardziej spersonalizowany.

Wystarczy wykonać poniższe polecenie, aby otworzyć interaktywną aplikację i intuicyjnie przeglądać oraz podglądać różne motywy terminala:

```sh
x theme
```

![x theme](/pl/image/mod/theme.1_1.webp)

- W interaktywnej aplikacji możesz wygodnie wybierać i dostrajać motywy:
    - **Górna część** pokazuje listę motywów:
        - **Najbardziej z lewej** znajdują się kategorie motywów, takie jak `cvus`, `scv` itd.;
        - **Środkowa część** oznacza różne schematy kombinacji komponentów, takie jak `el` dla stylu zwięzłego czy `dracula` dla stylu ciemnego;
        - **Najbardziej z prawej** znajdują się schematy kolorów, takie jak `blue-1`, `orange-2` itd.
    - **Dolna część** pokazuje podgląd na żywo aktualnie wybranego motywu, dzięki czemu możesz go wypróbować przed zastosowaniem.

## Podgląd aktualnie używanego motywu

Nazwy motywów przyjmują format `<schemat_komponentów/schemat_kolorów>`, na przykład `el/1`, `el/blue-2`.

`el` oznacza schemat kombinacji komponentów, `blue` oznacza odcień niebieski jako dominujący, `1` oznacza jaśniejsze kolory, a `2` — ciemniejsze.

```sh
x theme current
```

![x theme current](/pl/image/mod/theme.1_2.webp)

## Ustawianie motywu

Moduł `x theme` ma wbudowane ponad `120` motywów. Wszystkie dostępne motywy możesz szybko zobaczyć poleceniem `x theme ls -a`.

Jeśli chcesz zmienić motyw terminala, użyj polecenia `x theme use`, aby zastosować nowy motyw w środowisku globalnym:

::::ul
::: li Zastosuj motyw `el`

```sh
x theme use el
```

:::
::: li Zastosuj motyw `dracula/orange-1`

```sh
x theme use dracula/orange-1
```

:::
::: li Tryb losowego motywu

```sh
x theme use random
```

:::
::::

![x theme use random](/pl/image/mod/theme.1_3.webp)

::: tip
Wspomniany wyżej `random` to tryb losowego motywu, który przy każdym otwarciu nowej sesji shella automatycznie wybiera inny motyw, dzięki czemu wygląd terminala zawsze jest świeży. (Potraktuj to jak motyw-żartobliwy easter egg~)
:::

---
[Więcej] Więcej informacji o module motywów znajdziesz na oficjalnej stronie x-cmd — x-cmd.com/mod/theme
