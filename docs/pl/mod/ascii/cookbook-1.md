---
url: /pl/mod/ascii/cookbook-1.md
---

# x ascii - Grafika ASCII i narzędzia

Moduł `x ascii` udostępnia zestaw poleceń do zadań związanych z ASCII: odpytywanie tabeli ASCII, generowanie tekstu w grafice ASCII, konwersję obrazów na grafikę ASCII, rysowanie wykresów liniowych ASCII, renderowanie diagramów Mermaid aż po symulację fajerwerków ASCII.

## Odpytywanie tabeli ASCII

Użyj podpolecenia `table`, aby odpytać tabelę ASCII. Polecenie obsługuje kilka formatów wyjścia i w razie potrzeby pozwala filtrować określone zakresy znaków.

::::ul
::: li Wyjście tabeli ASCII w formacie CSV

```bash
# Wyjście tabeli ASCII w formacie CSV
x ascii table --csv
```

:::
::: li Wypisanie kodów liter małych

```bash
# Wypisz kody ASCII wszystkich liter małych
x ascii table lower
```

:::
::: li Wyszukanie Ctrl-A

```bash
# Zwróć kod ASCII dla Ctrl-A
x ascii table ^A
```

:::
::: li Wyszukanie `0x11`

```bash
# Zwróć kod ASCII dla 0x11
x ascii table 0x11
```

:::
::::

## Generowanie tekstu w grafice ASCII

Podpolecenie `cfonts` (lub `cfont`) zamienia tekst w grafikę ASCII. Możesz dostosować czcionkę, kolory, kolory tła i wyrównanie tekstu.

::::ul
::: li Wyrenderowanie `x-cmd` jako grafiki ASCII

```bash
# Zamień ciąg "x-cmd" na grafikę ASCII
x ascii cfont x-cmd
```

:::
::: li Gradient `red,blue`

```bash
# Zamień "x-cmd" na grafikę ASCII z gradientem czerwono-niebieskim
x ascii cfont x-cmd -g red,blue
```

:::
::: li Czerwone tło, wyrównanie do środka

```bash
# Zamień "x-cmd" na grafikę ASCII z czerwonym tłem i wyrównaniem do środka
x ascii cfont x-cmd -a center -b red
```

:::
::::

## Obraz na grafikę ASCII

Podpolecenie `imagec` używa `ascii-image-converter`, aby zamieniać obrazy na grafikę ASCII. Musisz podać ścieżkę pliku obrazu jako argument.

::::ul
::: li Obraz na grafikę ASCII

```bash
# Zamień obraz na grafikę ASCII (zastąp <image_path> własną ścieżką)
x ascii imagec <image_path>
```

:::
::::

::: tip
Zastąp `<image_path>` własną ścieżką do pliku obrazu. Obsługiwane są popularne formaty, takie jak PNG, JPG czy GIF.
:::

## Rysowanie wykresów liniowych ASCII

Podpolecenie `graph` rysuje wykresy liniowe ASCII na podstawie danych wejściowych. Dane wejściowe to zwykle kolumna wartości, na przykład wygenerowana poleceniem `seq`.

::::ul
::: li Prosty wykres liniowy ASCII

```bash
# Narysuj prosty wykres liniowy ASCII
seq 1 10 | x ascii graph
```

:::
::::

## Renderowanie diagramów Mermaid

Podpolecenie `mermaid` pozwala renderować diagramy Mermaid w terminalu. Musisz podać kod Mermaid na wejściu.

::: tip
Kod Mermaid zwykle przekazuje się do polecenia przez potok, na przykład:
```bash
echo 'graph TD; A-->B;' | x ascii mermaid
```
:::

## Symulacja fajerwerków ASCII

Podpolecenie `firework` pobiera i uruchamia `firework-rs`, aby zasymulować fajerwerki ASCII. Możesz wybierać różne efekty demo.

::::ul
::: li Demo 1 z fajerwerkami

```bash
# Pokaż fajerwerki ASCII korzystając z demo 1
x ascii firework -d 1
```

:::
::::

::: warning
Naciśnij `esc`, aby wyjść z programu fajerwerków
:::

## Podsumowanie

Moduł `x ascii` udostępnia bogaty zestaw narzędzi, które ułatwiają tworzenie i przetwarzanie różnych dzieł w grafice ASCII. Od prostych odpytań kodów ASCII przez złożoną konwersję obrazów po symulację fajerwerków — ten moduł zapewnia wygodne interfejsy wiersza poleceń.

Odwiedź [https://x-cmd.com/mod/ascii](https://x-cmd.com/mod/ascii), aby dowiedzieć się więcej.
