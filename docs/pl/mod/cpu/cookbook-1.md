---
url: /pl/mod/cpu/cookbook-1.md
---

# Koniec z grzebaniem w sysctl po informacje o CPU

Skrypty czasem potrzebują informacji o CPU do logiki rozgałęzień: ile rdzeni, jaka architektura, ile rdzeni P, a ile E. Polecenie `sysctl -a | grep cpu` zalewa terminal — przydatne pola są tam pogrubione, a Ty musisz je samodzielnie wydobyć.

`x cpu` układa najważniejsze pola wprost, a dodatkowo pokazuje obciążenie w czasie rzeczywistym, aż do poziomu wykorzystania każdego rdzenia.

## Szybki start

```bash
x cpu              # informacje o sprzęcie + obciążenie w czasie rzeczywistym
```

![x cpu](/pl/image/mod/cpu.1_1.webp)

Podpolecenia `x cpu` są pogrupowane według przeznaczenia:

- **`x cpu`**: informacje o sprzęcie i obciążenie w czasie rzeczywistym w jednym widoku, najczęściej używany tryb
- **`x cpu info`**: tylko informacje o sprzęcie — architektura, liczba rdzeni, rdzenie P/E, częstotliwość i inne pola statyczne
- **`x cpu stat`**: tylko obciążenie w czasie rzeczywistym, aż do wykorzystania każdego rdzenia
- **`x cpu endianness`**: wykrywanie kolejności bajtów, przydatne przy kompilacji krzyżowej

## FAQ

### P: stat pokazuje błąd lub brak danych?

W systemie macOS `x cpu stat` wymaga python3 do wywołania API systemowego (`host_statistics64` dla ogólnego obciążenia, `host_processor_info` dla wykorzystania każdego rdzenia). W Linuksie czyta `/proc/stat` bezpośrednio, bez dodatkowych zależności.

### P: Jak używać rdzeni P i E w skryptach?

Rdzenie P to rdzenie wydajnościowe (wysoka częstotliwość, duży cache), a rdzenie E to rdzenie efektywnościowe (niskie zużycie energii). Wskazówki dotyczące konkretnego użycia w skryptach znajdziesz w sekcji „Dostrojenie kompilacji" powyżej. Kilka praktycznych wskazówek:

- **Dostrojenie kompilacji**: liczba rdzeni P wyznacza optymalny poziom równoległości dla `make -j`, zwykle ustawiany na liczbę rdzeni P + 1
- **Planowanie zadań w tle**: ogranicz zadania o niskim priorytecie (jak rotacja logów czy synchronizacja kopii zapasowych) do liczby rdzeni E, aby nie rywalizowały o zasoby rdzeni P
- **Monitorowanie wydajności**: w wykorzystaniu każdego rdzenia w `x cpu stat` pierwszych N rdzeni to zwykle rdzenie P — obserwuj, czy ich obciążenia są zrównoważone

### P: info pokazuje zbyt wiele pól — na czym skupić uwagę?

Do szybkiego spojrzenia na specyfikację CPU wystarczy `x cpu info --simple`. Pełne wyjście przydaje się przy integracji ze skryptami lub do głębszego debugowania, z polami takimi jak hierarchia cache (L1/L2/L3), flagi, flagi funkcji ARM i inne szczegóły niskiego poziomu.
