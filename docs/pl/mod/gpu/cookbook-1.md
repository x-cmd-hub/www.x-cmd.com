---
url: /pl/mod/gpu/cookbook-1.md
---

# Sprawdzanie obciążenia GPU na macOS bez ciągłego przełączania się

Sprawdzanie obciążenia GPU na macOS jest zaskakująco trudne — System Report pokazuje tylko informacje o sprzęcie, a Activity Monitor nie pokazuje wykorzystania GPU. Podczas uruchamiania modeli albo diagnozowania problemów z grafiką często chcesz wiedzieć, czy GPU w ogóle pracuje, ale nie ma jednego miejsca, gdzie zobaczysz zarówno informacje o sprzęcie, jak i bieżące obciążenie.

`x gpu` łączy informacje o sprzęcie z bieżącym obciążeniem w jednym poleceniu.

## Szybki start

```bash
x gpu          # informacje o sprzęcie + obciążenie w czasie rzeczywistym
```

![x gpu](/pl/image/mod/gpu.1_1.webp)

Podpolecenia dla różnych potrzeb:

- **`x gpu`**: informacje o sprzęcie i obciążenie w czasie rzeczywistym w jednym widoku, najpełniejszy wariant
- **`x gpu info`**: tylko informacje o sprzęcie — model GPU, liczba rdzeni, wersja Metal i inne pola statyczne
- **`x gpu stat`**: tylko obciążenie w czasie rzeczywistym — wykorzystanie GPU i zużycie pamięci

## Najczęściej zadawane pytania

### Q: Co obejmuje wykorzystanie GPU?

`x gpu stat` wypisuje trzy wymiary wykorzystania: **wykorzystanie GPU** (ogólne obciążenie obliczeniowe), **wykorzystanie renderera** (obciążenie potoku renderowania) oraz **wykorzystanie tilera** (obciążenie przetwarzania wierzchołków). Do pełnej oceny aktywności GPU potrzebujesz wszystkich trzech — patrzenie na tylko jeden wynik może wprowadzać w błąd.

### Q: Dlaczego info pokazuje informacje o wyświetlaczach?

Polecenie `system_profiler SPDisplaysDataType` w macOS raportuje informacje o GPU i wyświetlaczach razem. `x gpu info` zachowuje to, dzięki czemu jednym poleceniem możesz ocenić pełne możliwości graficzne maszyny — specyfikację GPU, obsługę Metal i podłączone wyświetlacze.

### Q: Jak pola możliwości Metal mają się do rzeczywistej wydajności?

`raytracing: True` oznacza, że sprzęt obsługuje przyspieszenie śledzenia promieni, ale rzeczywista wydajność zależy od modelu GPU — wydajność śledzenia promieni w M1 jest znacznie niższa niż w M3. Tych pól lepiej używać do **ustalenia dostępności funkcji** (czy może działać), a nie do oceny wydajności (jak szybko). Do oceny wydajności służą dane o wykorzystaniu w czasie rzeczywistym z `x gpu stat`.

### Q: Dlaczego na Linuksie nie mogę odczytać danych o wykorzystaniu dla kart NVIDIA?

`x gpu stat` odczytuje `gpu_busy_percent` i `mem_busy_percent` z `/sys/class/drm/card*/device/` na Linuksie, bez żadnych zależności. Zamknięty sterownik NVIDIA (moduł jądra `nvidia`) **nie udostępnia jednak pełnych danych o wykorzystaniu przez podsystem DRM** — w `/sys/class/drm/` może nie być odpowiednich wpisów albo dane mogą być puste.

### Q: Czym różnią się dane zintegrowanego i dedykowanego GPU w laptopach z dwiema kartami?

Laptopy z Linuksem często mają zintegrowany GPU (Intel/AMD) i dedykowany GPU (NVIDIA). `x gpu` wymienia wszystkie urządzenia GPU z katalogu `/sys/class/drm/`, ale pamiętaj:

- Dane o wykorzystaniu zintegrowanego GPU są zwykle kompletne i dostępne
- Dane o wykorzystaniu dedykowanego GPU zależą od rodzaju sterownika
- Po przełączeniu aktywnej karty (na przykład za pomocą `prime-run` lub `optimus-manager`) użyj `x gpu info --fresh`, aby wymusić odświeżenie pamięci podręcznej
