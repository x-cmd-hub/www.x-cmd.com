---
url: /pl/mod/sysctl/cookbook-1.md
---

# x sysctl | ulepszony podgląd parametrów jądra

`sysctl` to polecenie służące do oglądania i modyfikowania parametrów jądra, ale wyjście natywnej wersji jest rozwlekłe i trudne do odczytania. **x sysctl** udostępnia bardziej intuicyjny interfejs interaktywny, dzięki czemu przeglądanie parametrów jądra staje się proste i wydajne.

## Szybki start

### Interaktywne przeglądanie (domyślnie)

```bash
x sysctl
```

Uruchamia interaktywny interfejs TUI w terminalu:
- Nawigacja za pomocą strzałek na klawiaturze
- Podgląd nazw parametrów i ich bieżących wartości w czasie rzeczywistym
- Naciśnij `q`, aby wyjść

### Wyszukiwanie konkretnych parametrów

```bash
x sysctl fz
```

Uruchamia interaktywne wyszukiwanie fzf:
- Wpisuj słowa kluczowe, aby filtrować w czasie rzeczywistym (na przykład `vm` dla parametrów związanych z maszyną wirtualną)
- Obsługa dopasowania rozmytego
- Naciśnij Enter, aby zobaczyć szczegóły wybranego parametru

### Przetwarzanie skryptowe (format TSV)

```bash
x sysctl --tsv
```

Wyjście w formacie TSV, odpowiednie do skryptów:
```
vm.swapusage	kern.osrevision	hw.memsize
...
```

## Typowe scenariusze

### Podgląd parametrów związanych z pamięcią

```bash
x sysctl fz
# Następnie wpisz: memsize
```

Szybko znajdź parametry związane z pamięcią, takie jak `hw.memsize` czy `hw.memsize_usable`.

### Sprawdzenie informacji o wersji systemu

```bash
x sysctl | grep kern.osrelease
```

### Eksport wszystkich parametrów do pliku

```bash
x sysctl --tsv > sysctl_all.txt
```

## Porównanie formatów wyjścia

| Format | Polecenie | Zastosowanie |
|--------|---------|----------|
| **TUI** | `x sysctl` | Interaktywne przeglądanie |
| **TSV** | `x sysctl --tsv` | Przetwarzanie skryptowe |
| **CSV** | `x sysctl --csv` | Import do arkusza kalkulacyjnego |
| **Raw** | `x sysctl --raw` | Format surowy |

## Porównanie z natywnym sysctl

| Funkcja | Natywny sysctl | x sysctl |
|---------|---------------|----------|
| Interaktywne przeglądanie | ❌ | ✅ interfejs TUI |
| Wyszukiwanie rozmyte | ❌ | ✅ obsługa fzf |
| Wyjście strukturalne | ❌ | ✅ TSV/CSV |
| Podgląd wszystkich parametrów | `sysctl -a` | `x sysctl --tsv` |

## Uwagi

- **Tryb tylko do odczytu**: x sysctl służy przede wszystkim do oglądania parametrów; modyfikacja nadal wymaga natywnego `sysctl`
- **Uprawnienia**: niektóre wrażliwe parametry wymagają uprawnień root do wyświetlenia
- **macOS a Linux**: nazwy parametrów się różnią, x sysctl dostosowuje się automatycznie
