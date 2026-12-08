---
url: /pl/start/ls.md
---

# ls — przeglądanie plików

Przeglądanie plików i zarządzanie nimi to częste zadania. Poza yazi, eza, lf i ranger x-cmd opracował też `ls` i `stat`, które zależą wyłącznie od shella/awk, oraz `ll` oparte na fzf.

Różne narzędzia sprawdzają się w różnych scenariuszach — wybierz według rzeczywistych potrzeb.

## Moduły x-cmd

::::ul
:::li Moduł ls
- Zależy wyłącznie od shella/awk, bez zależności zewnętrznych
- Dostępny już w samym rdzeniowym pakiecie x-cmd o wielkości 1MB
- Dobry do przeglądania głębokich katalogów, takich jak drzewa źródeł projektów Java
:::

:::li Moduł stat
- Zależy wyłącznie od shella/awk
- Podgląd szczegółowego stanu pliku
:::

:::li Moduł ll
- Zależy od fzf (pobieranego automatycznie)
- Dobry do wyszukiwania i lokalizowania plików w dużych katalogach
- Szybka nawigacja strzałkami
- Podgląd danych za pomocą narzędzi ogólnego przeznaczenia (jq, yq, bat itd.)
:::
::::

## Narzędzia pkg

### eza

eza to następca exa, napisany w Rust, wspierający wiele trybów przeglądania.

```bash
x eza
```

```bash
x env use eza
eza
```

### yazi

```bash
x yazi
```

Menedżer plików w terminalu napisany w Rust.

### lf

```bash
x lf
```

Albo

```bash
x env use lf
lf
```

### ranger

Menedżer plików napisany w Pythonie.

## Płaska lokalizacja plików

- **find**: klasyczne polecenie wyszukiwania
- **fd**: bardziej przyjazna użytkownikowi alternatywa dla find
- **rg**: rekurencyjne przeszukiwanie zawartości plików

## Generowanie drzew katalogów

### Polecenie tree

```bash
x cosmo tree
```

### eza --tree

```bash
x eza --tree
x eza -T
```

## Podsumowanie

Różne narzędzia sprawdzają się w różnych scenariuszach:

| Scenariusz | Zalecane narzędzie |
|----------|-------------------|
| Lekkie przeglądanie | ls, stat |
| Przeszukiwanie dużych zbiorów plików | ll |
| Nowoczesne listowanie | eza |
| Pełny menedżer plików | yazi, lf, ranger |
| Drzewa katalogów | tree, eza -T |
| Wyszukiwanie plików | fd, rg |

x-cmd obniża barierę instalacji, pozwalając użytkownikom swobodniej wybierać narzędzie odpowiednie do swojego scenariusza.
