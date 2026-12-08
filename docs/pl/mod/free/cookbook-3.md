---
url: /pl/mod/free/cookbook-3.md
---

# Model pamięci Linuksa a interpretacja w x free

## Prawda o statystykach pamięci w Linuksie

Jądro Linuksa stosuje strategię **oportunistycznego cache'owania**: wykorzystuje wolną pamięć do cache'owania danych plików, gdy tylko jest to możliwe, i natychmiast zwalnia cache, gdy aplikacje potrzebują pamięci.

`x free` odczytuje `/proc/meminfo`, aby dać przegląd pamięci:

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## Znaczenie pól

| Pole | Źródło | Opis |
|-------|--------|-------------|
| **total** | MemTotal | Całkowita pamięć fizyczna |
| **used** | MemTotal - MemFree | Zużyta pamięć (wraz z cache) |
| **free** | MemFree | Całkowicie wolna pamięć |
| **shared** | Shmem | Pamięć współdzielona (tmpfs itd.) |
| **buff/cache** | Buffers + Cached | Cache plików i bufory |
| **available** | MemAvailable | Pamięć dostępna wg szacunku jądra |

**Kluczowa uwaga**: wysokie `used` nie oznacza presji na pamięć, bo `buff/cache` można odzyskać w każdej chwili.

## Tożsamości

```
total = used + free
used  = Aplikacje + Dane jądra + buff/cache
available ≈ free + odzyskiwalny buff/cache
```

`available` to wartość oszacowana przez jądro, zwykle mniejsza niż `free + buff/cache`, ponieważ część cache to aktywne strony plików, których nie da się natychmiast zwolnić.

## Różnice względem wersji dla macOS

Wersja dla macOS używa **widoku dwuwarstwowego Detail/vm_stat**, aby poradzić sobie ze złożoną kompresją pamięci, natomiast wersja linuksowa zachowuje **jednowarstwowy format standardowy**:

- Linux nie ma mechanizmu kompresji pamięci (brak kolumny compressed)
- Linuksowe `buff/cache` odpowiada macOS-owemu `cache + purgeable`
- Linux używa standardowego formatu polecenia `free`, co ułatwia przejście użytkownikom

## Znaczenie kolorów

| Element | Kolor | Znaczenie |
|---------|-------|---------|
| **Etykieta Mem:/Swap:** | Cyan | Identyfikator pamięci |
| **used** | Zależy od zużycia | >80% czerwony, 50-80% żółty, <50% zielony |
| **free/available** | Zależy od dostępności | Zielony przy zapasie, czerwony przy niedoborze |
| **buff/cache** | Zielony | Cache możliwy do odzyskania |

Kolory wskazują poziom presji na pamięć, a nie bezwzględną możliwość odzyskania.

## Kiedy się martwić

| Scenariusz | Kryterium | Sugestia |
|----------|----------|------------|
| 🟢 **Zdrowy** | `available` > 20% ogółem | Nic nie trzeba robić |
| 🟡 **Uwaga** | `available` < 10% ogółem | Obserwuj trend |
| 🔴 **Niebezpieczeństwo** | `available` < 5% ogółem | Zamknij aplikacje lub dodaj pamięć |

**Zużycie swap**: niewielkie zużycie jest normalne, >80% oznacza poważny niedobór pamięci.
