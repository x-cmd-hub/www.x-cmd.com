---
url: /pl/mod/free/cookbook-4.md
---

# Zestaw narzędzi do analizy pamięci w macOS | Kompletny łańcuch narzędzi od systemu do procesu

Podczas gdy `x free` daje przejrzysty przegląd pamięci na poziomie systemu, x-cmd oferuje zestaw profesjonalnych narzędzi do głębszej, bardziej szczegółowej analizy. Ten artykuł poprowadzi Cię przez wybór właściwego narzędzia do Twoich potrzeb — od poziomu systemu po poziom procesów.

## Macierz pozycjonowania narzędzi

| Narzędzie | Pozycjonowanie | Najlepsze do | Interaktywne |
|------|-------------|----------|-------------|
| **x free** | przegląd systemu | szybkie zrozumienie ogólnego stanu pamięci | nie |
| **x btop** | szczegóły pojedynczego procesu | badanie zużycia pamięci przez konkretny proces | tak |
| **x btm** | statystyki drzewa procesów | oglądanie scalonej pamięci procesów nadrzędnych i potomnych | tak |
| **x ps** | szybkie zapytanie | szybka kontrola pamięci procesów z wiersza poleceń | nie |
| **m mem** | surowe dane niskopoziomowe | oglądanie wszystkich liczników vm_statistics64 | nie |

## x free: pierwszy wybór na poziomie systemu

Omówione już szczegółowo, jego możliwości obejmują:
- architekturę dwuwarstwową (Detail + vm_stat), która pomaga zrozumieć przydział pamięci
- kodowanie kolorami, dzięki któremu od razu odróżnisz pamięć możliwą do wyzwolenia od tej, która taka nie jest
- idealne rozwiązanie jako **pierwszy krok** analizy

```bash
# Szybka kontrola
x free

# Wyjście CSV do skryptów
x free --csv

# Monitorowanie ciągłe
x free -s 2
```

## x btop: potężne narzędzie analizy na poziomie procesów

`x btop` to najbardziej kompleksowy monitor zasobów, szczególnie przydatny przy **ustalaniu, który konkretny proces zużywa pamięć**.

### Szybkie uruchomienie (widok skupiony na procesach)

```bash
x btop -p 1
```

Parametr `-p 1` uruchamia narzędzie od razu w widoku skupionym na procesach, pokazując:
- RSS (Resident Set Size) każdego procesu
- VMS (Virtual Memory Size) każdego procesu
- wykresy trendów zużycia pamięci w czasie rzeczywistym

### Podstawowe operacje

| Skrót | Funkcja | Scenariusz analizy pamięci |
|----------|----------|--------------------------|
| `m` | sortowanie według pamięci | szybkie znajdowanie pożeraczy pamięci |
| `/` | filtr wyszukiwania | wpisz 'chrome', aby zobaczyć procesy Chrome |
| `p` | następny preset | zmiana układu widoku |
| `Shift+p` | poprzedni preset | zmiana układu widoku |
| `?` | panel pomocy | wyświetlenie wszystkich skrótów |
| `q` | wyjście | |

### 4 widoki presetów

```bash
x btop -p 0  # Domyślny: zrównoważone wyświetlanie wszystkich zasobów
x btop -p 1  # Skupiony na procesach: największy obszar na listę procesów (zalecany do analizy pamięci)
x btop -p 2  # Skupiony na procesorze: największy obszar na wykresy CPU
x btop -p 3  # Skupiony na sieci: największy obszar na ruch sieciowy
```

## x btm: scalone statystyki drzewa procesów

`x btm` jest podobne do `x btop`, ale udostępnia **widok drzewa procesów**, idealny do analizy **relacji między procesami nadrzędnymi a potomnymi**.

### Kluczowa funkcja: tryb drzewa

Naciśnij `t`, aby przełączyć tryb drzewa, wyświetlając procesy w hierarchii nadrzędny–potomny:

```
chrome (parent)
├── chrome Helper (GPU)      234 MiB
├── chrome Helper (Renderer) 189 MiB
├── chrome Helper (Renderer) 156 MiB
├── chrome Helper (Plugin)    89 MiB
└── ...
```

**Wartość**: widzisz **całkowite zużycie pamięci** przez Chrome, wraz ze wszystkimi procesami potomnymi, zamiast rozproszonych pojedynczych procesów.

### Scenariusze zastosowania

- analiza całkowitego zużycia pamięci przez przeglądarkę (Chrome/Safari)
- analiza całkowitej pamięci IDE (VS Code) wraz z procesami jego wtyczek
- analiza pamięci grup procesów w architekturze mikrousług

## x ps: lekka i szybka zapytanie

Gdy nie chcesz uruchamiać interaktywnego interfejsu, a jedynie **rzucić okiem na pamięć procesów** z wiersza poleceń:

```bash
# Wyświetl 10 największych procesów posortowanych według pamięci
x ps -m | head -10

# Zobacz konkretny proces
x ps -p chrome

# Format zwięzły
x ps --no-header -o pid,comm,rss
```

**Możliwości**:
- natychmiastowe uruchomienie (bez inicjalizacji interfejsu)
- wygodne wywoływanie w skryptach
- łączenie z `watch` dla prostego monitorowania: `watch -n 2 'x ps -m | head -5'`

## m mem: ekspert od danych niskopoziomowych

`m mem` wyświetla wszystkie pola struktury **vm_statistics64**, czyli surowych danych najniższego poziomu.

```bash
m mem
```

Przykładowe wyjście:
```
Size Per Page                 :       16384 (       16.000 KB )
Pages free                    :      131234 (        2.001 GB )
Pages active                  :      599703 (        9.145 GB )
Pages inactive                :      595135 (        9.078 GB )
Pages speculative             :         254 (        3.969 MB )
...
```

**Scenariusze zastosowania**:
- surowe dane referencyjne przy debugowaniu problemów z pamięcią
- weryfikowanie logiki obliczeń `x free`
- uzyskiwanie precyzyjnych statystyk na poziomie stron pamięci

**Uwaga**: wyjście to surowe liczby, wymagające ręcznej interpretacji i obliczeń.

## Przepływ pracy z kombinacją narzędzi

### Scenariusz 1: Odkrywanie niedoboru pamięci

```bash
# 1. Najpierw sprawdź przegląd systemu (potwierdź, że pamięć rzeczywiście się kończy)
x free

# 2. Znajdź procesy zjadające pamięć
x btop -p 1
# Naciśnij 'm', aby posortować i zobaczyć, kto zużywa

# 3. Jeśli to aplikacja wieloprocesowa, np. przeglądarka, użyj btm dla łącznego zużycia
x btm
# Naciśnij 't', aby wejść w tryb drzewa
```

### Scenariusz 2: Automatyzacja skryptowa

```bash
# Pobierz stan pamięci systemu (format CSV do skryptów)
x free --csv --no-header

# Pobierz pamięć procesów (Top 5)
x ps -m | head -5
```

### Scenariusz 3: Głębokie debugowanie

```bash
# Oglądaj jednocześnie kilka źródeł danych
x free &      # Terminal 1: przegląd
x btop -p 1   # Terminal 2: szczegóły procesów
m mem         # Terminal 3: referencja surowych danych
```

## Przewodnik wyboru

| Twoja potrzeba | Zalecane narzędzie | Powód |
|-----------|------------------|--------|
| Szybka kontrola, czy pamięci wystarcza | `x free` | najbardziej zwięzłe, duża gęstość informacji |
| Znalezienie procesu, który zużywa pamięć | `x btop -p 1` | sortowanie według pamięci jest najbardziej intuicyjne |
| Oglądanie łącznej pamięci Chrome/VS Code | `x btm` | scalone statystyki w trybie drzewa |
| Ekstrakcja danych o pamięci w skryptach | `x free --csv` / `x ps` | tryb nieinteraktywny, stabilny format wyjścia |
| Debugowanie problemów z pamięcią | `m mem` | surowe dane najniższego poziomu |

## Podsumowanie

x-cmd udostępnia **warstwowy, stopniowany** łańcuch narzędzi do analizy pamięci:

1. **x free** - odpowiada na poziomie systemu na pytanie „dokąd zniknęła pamięć”
2. **x btop/x btm** - odpowiada na poziomie procesów na pytanie „kto zużywa pamięć”
3. **x ps** - szybkie, lekkie zapytanie
4. **m mem** - tryb eksperta, surowe dane

Wybierz właściwe narzędzie dla swojego scenariusza, aby sprawnie znajdować i rozwiązywać problemy z pamięcią.
