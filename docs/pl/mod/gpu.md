---
url: /pl/mod/gpu.md
---
# x gpu

Narzędzie GPU z trzema trybami (sum/info/stat), wieloplatformowe ze spójnym formatem wyjścia


::: tip
Chcesz pełny obraz? `x gpu` łączy info (możliwości sprzętu) i stat (bieżące obciążenie)
:::

::: tip
Zbierasz statystyki w skrypcie? `x gpu stat` wypisuje tylko bieżące wykorzystanie/pamięć, gotowy na potoki
:::

::: tip
Potrzebujesz możliwości Metal, wyświetlacza i częstotliwości odświeżania? `x gpu info` nie zawiera wykorzystania
:::

::: tip
W macOS info jest domyślnie cache'owane przez 1 dzień; dodaj `--fresh`, aby ponownie uruchomić system_profiler/ioreg
:::

::: tip
Wystarczą podstawowe dane? `x gpu info --simple` pomija dodatkowe pola Metal API i IOKit
:::


## Przykłady

Przykład: Pokaż pełny przegląd GPU (info + stat)

```sh
x gpu
```

Przykład: Pokaż tylko statyczne informacje sprzętowe GPU

```sh
x gpu info
```

Przykład: Pokaż podstawowe informacje o GPU

```sh
x gpu info --simple
```

Przykład: Wymuś odświeżenie pamięci podręcznej i ponownie pobierz informacje o GPU

```sh
x gpu info --fresh
```

Przykład: Pokaż tylko bieżące wykorzystanie GPU

```sh
x gpu stat
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x gpu sum](/pl/mod/gpu/sum.md) | Łączy "x gpu info" i "x gpu stat" w jedno wyjście (tak samo jak uruchomienie samego "x gpu") |
| [x gpu info](/pl/mod/gpu/info.md) | Pokaż tylko statyczne informacje sprzętowe GPU — bez statystyk wykorzystania |
| [x gpu stat](/pl/mod/gpu/stat.md) | Pokaż tylko wykorzystanie GPU i zużycie pamięci w czasie rzeczywistym — bez informacji o sprzęcie |
