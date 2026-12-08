---
url: /pl/mod/cpu.md
---
# x cpu

Narzędzie CPU z trzema trybami:
- "x cpu" (domyślnie = sum): informacje statyczne + obciążenie w czasie rzeczywistym w jednym widoku
- "x cpu info": tylko statyczne informacje o sprzęcie (model, pamięć podręczna, funkcje ARM itd.)
- "x cpu stat": tylko obciążenie CPU w czasie rzeczywistym (ogólne + na rdzeń)

Obsługuje również wykrywanie kolejności bajtów. Wspólne wyjście na różnych platformach.


::: tip
Na Macach z Apple Silicon (np. M1/M2/M3) pierwsze 2 rdzenie (cpu0, cpu1) to rdzenie efektywności (E-cores), a pozostałe 8 to rdzenia wydajnościowe (P-cores). Uruchom `x cpu` lub `x cpu stat`, aby zobaczyć obciążenie w czasie rzeczywistym każdego rdzenia i jego typ.
:::


## Przykłady

Przykład: Wyświetl pełny przegląd CPU (info + stat)

```sh
x cpu
```

Przykład: Pokaż tylko statyczne informacje o sprzęcie CPU

```sh
x cpu info
```

Przykład: Pokaż podstawowe informacje o CPU

```sh
x cpu info --simple
```

Przykład: Pokaż tylko obciążenie CPU w czasie rzeczywistym

```sh
x cpu stat
```

Przykład: Wykryj kolejność bajtów w systemie

```sh
x cpu endianness
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cpu sum](/pl/mod/cpu/sum.md) | Najpierw wyświetla wszystkie statyczne pola sprzętu, a następnie dodaje statystyki obciążenia CPU w czasie rzeczywistym (to samo co uruchomienie samego "x cpu") |
| [x cpu info](/pl/mod/cpu/info.md) | Pokaż tylko statyczne informacje o sprzęcie CPU — bez statystyk obciążenia. |
| [x cpu stat](/pl/mod/cpu/stat.md) | Pokaż tylko statystyki obciążenia CPU w czasie rzeczywistym — bez informacji o sprzęcie. |
| [x cpu endianness](/pl/mod/cpu/endianness.md) | Wykryj kolejność bajtów w systemie (l dla little-endian, b dla big-endian) |
